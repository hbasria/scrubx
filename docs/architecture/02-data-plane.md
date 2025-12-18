# Data-plane Detayları (XDP + AF_XDP)

Bu doküman, bir paketin ScrubX’e **girdiği andan çıktığı ana kadar**
data-plane üzerinde hangi adımlardan geçtiğini **deterministik** şekilde açıklar.

Amaç:
- “Bu paket neden düştü?” sorusuna net cevap verebilmek
- XDP ve AF_XDP sınırlarının bilinmesi
- Performans ve güvenlik varsayımlarının açık olması

---

## 1. Paket yaşam döngüsü (yüksek seviye)

Bir paket ScrubX’te şu yoldan geçer:

NIC RX
→ XDP (C)
→ DROP
→ PASS → Kernel Stack
→ REDIRECT → AF_XDP (Rust)


Bu karar **kernel stack’e girmeden önce** verilir.

---

## 2. XDP aşaması (en kritik hot path)

XDP, ScrubX’in en performans kritik bileşenidir.
Burada yapılan her işlem paket başına **sabit ve düşük maliyetli** olmalıdır.

### 2.1 XDP giriş noktası

- Her RX queue için XDP programı çalışır
- Program **per-packet** çağrılır
- Program state’i minimum tutar (per-CPU map’ler)

---

### 2.2 Adım 1 — Malformed paket kontrolü

Amaç:
- Kernel crash riskini sıfıra yaklaştırmak
- Crafted packet’lerle verifier dışı davranışı engellemek

Kontroller:
- `data_end` sınırları
- Ethernet header uzunluğu
- VLAN tag sayısı (max 2)
- IP header length (ihl)
- L4 header erişim sınırları

Sonuç:
- Geçersiz paket → `XDP_DROP`
- Sayaç: `drop_reason = malformed`

> Bu adım **her pakette** çalışır ve atlanamaz.

---

### 2.3 Adım 2 — Tenant çözümleme

Amaç:
- Paketi doğru müşteri/tenant bağlamına almak

Yöntem:
- Key: `(ifindex, vlan_id)`
- Map: `tenant_map`
- Value: `tenant_id`

Akış:
- VLAN yoksa `vlan_id = 0`
- Map’te tenant yoksa:
  - Default davranış: DROP
  - (konfigüre edilebilir)

> Tenant çözümü **stateful değildir**; sadece lookup.

---

### 2.4 Adım 3 — Panic / bypass kontrolü

Amaç:
- Operasyonel debug veya acil durumda
- Tenant için tüm filtreleri geçici olarak kapatmak

Kontrol:
- `tenant_cfg.flags & TFLAG_BYPASS`

Davranış:
- BYPASS aktif → `XDP_PASS`
- (Malformed paketler bu noktaya gelmez)

Bu kontrol:
- **Rate-limit**
- **Service allow**
- **Sampling**
adımlarından **önce** yapılır.

---

### 2.5 Adım 4 — Service allow list

Amaç:
- Tenant’ın hangi servisleri expose ettiğini sınırlamak

Key:
- `(tenant_id, proto, dst_port)`

Davranış:
- Eşleşme yok → tenant `block.action`
- Eşleşme var → devam

Notlar:
- L4 seviyesindedir
- L7 bilgisi kullanılmaz
- Port range’leri compile-time’da expand edilir

---

### 2.6 Adım 5 — Rate limiting (token bucket)

Amaç:
- Flood’ları erken kesmek
- Arka sistemleri korumak

Özellikler:
- Tenant bazlı
- Opsiyonel tenant+service bazlı
- Per-CPU state (lock yok)

Davranış:
- Limit aşıldı → `XDP_DROP`
- Sayaç: `drop_reason = rate_limit`

> Rate-limit **attack state** ile dinamik olarak scale edilebilir.

---

### 2.7 Adım 6 — Sampling / redirect kararı

Amaç:
- Tüm trafiği userspace’e almadan
- Attack tespiti için yeterli sinyal toplamak

Yöntem:
- Probabilistic sampling (ppm)
- Attack modunda daha agresif sampling

Karar:
- Sample seçildi → `XDP_REDIRECT` → AF_XDP
- Seçilmedi → `XDP_PASS`

---

### 2.8 XDP karar özeti

| Durum | Aksiyon |
|-----|-------|
| Malformed | DROP |
| Tenant yok | DROP (default) |
| Panic bypass | PASS |
| Service yok | tenant policy |
| Rate-limit | DROP |
| Sample seçildi | REDIRECT |
| Temiz trafik | PASS |

---

## 3. Kernel stack aşaması (PASS yolu)

`XDP_PASS` olan paketler:
- Normal Linux kernel stack’e girer
- Routing / policy routing uygulanır
- WireGuard (`wg0`) üzerinden müşteri firewall’ına yönlendirilir

Bu noktada:
- ScrubX artık pakete dokunmaz
- Stateful firewall/NAT müşteri tarafında olabilir

---

## 4. AF_XDP aşaması (userspace inspection)

AF_XDP **hot path değildir**.
Sadece sampling ile gelen paketler burada işlenir.

### 4.1 AF_XDP socket modeli

- Queue → socket (1:1)
- Her socket ayrı thread
- CPU affinity queue ile hizalı

---

### 4.2 AF_XDP agent ne yapar?

Her paket için:
- Tenant ID (userspace tenant_map lookup)
- Source IP çıkarımı
- TCP flag (SYN/ACK) sinyalleri
- Pencere istatistiklerine ekleme

Pencere sonunda (örn 1 saniye):
- pps / bytes
- unique source estimate
- top talkers
- attack sinyalleri

---

### 4.3 AF_XDP agent ne yapmaz?

- Paketleri ileri yönlendirmez
- DROP/PASS kararı vermez
- Kernel state’i doğrudan değiştirmez

Kararlar **control-plane** tarafından uygulanır.

---

## 5. Performance varsayımları

- XDP path: O(1) ortalama
- Map lookup sayısı: sabit ve sınırlı
- AF_XDP sampling oranı: düşük (ppm seviyesinde)
- Userspace CPU kullanımı: bounded

Yanlış yapılandırma riskleri:
- Aşırı sampling
- Büyük map’ler
- Yanlış CPU/IRQ pinning

---

## 6. Güvenlik varsayımları

- Kernel tarafı adversarial trafiğe dayanıklı
- Userspace crash olsa bile:
  - XDP çalışmaya devam eder
  - Trafik PASS/DROP kurallarına göre akar
- Panic bypass kontrollü ve audit edilebilir olmalıdır

---

## 7. Debug ve gözlenebilirlik

- `drop_cnt` per-CPU sayaçları
- Prometheus metrikleri
- AF_XDP window raporları

**Önemli ilke:**
> “Debug için hot path’i yavaşlatma.”

---

## 8. Bu doküman ne zaman güncellenir?

- XDP logic değiştiğinde
- Yeni decision point eklendiğinde
- Attack fingerprinting eklendiğinde

Bu doküman **data-plane’in sözleşmesidir**.
