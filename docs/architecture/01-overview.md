# ScrubX Mimari Genel Bakış (Architecture Overview)

Bu doküman, ScrubX’in **uçtan uca trafik akışını**, ana bileşenlerini ve
bu bileşenler arasındaki sorumluluk sınırlarını tanımlar.

Amaç:
- Geliştiricilerin “nerede kod yazıyorum?”u bilmesi
- Network/Security ekiplerinin “burada ne oluyor?”u net görmesi
- Operasyon sırasında yanlış varsayımların önüne geçilmesi

---

## 1. Yüksek seviye hedef

ScrubX, internetten gelen trafiği:

1. **En erken noktada** (NIC RX / XDP)
2. **Tenant-aware** şekilde
3. **Stateless ve ucuz kararlarla**
4. Temizleyip
5. Arkadaki müşteri altyapısına **güvenli bir L3 tünel** ile teslim etmeyi amaçlar.

Bu bir **scrubbing gateway**’dir, klasik firewall değildir.

---

## 2. Yüksek seviye mimari diyagram (mantıksal)

      Internet
          |
          v
    +----------------+
    |   NIC (eth0)   |
    +----------------+
          |
          v
    +----------------+
    |   XDP (C)      |
    |----------------|
    | - malformed    |
    | - tenant map   |
    | - service allow|
    | - rate limit   |
    | - drop reason  |
    +----------------+
       |        |

XDP_PASS| |XDP_REDIRECT (sampling)
v v
Kernel Stack AF_XDP (Rust)
| |
| |-- stats / attack signals
| |-- recommendations
| v
| Control-plane (Python)
| |
| |-- rules.yaml
| |-- recovery / panic
| |-- BPF map updates
| v
| Prometheus / Grafana
|
v
Policy Routing
|
v
WireGuard (wg0)
|
v
Customer Firewall / Router


---

## 3. Bileşenler ve sorumluluklar

### 3.1 Data-plane (Kernel) — XDP (C)

**Sorumluluklar**
- En erken aşamada karar vermek
- Kernel stack’i korumak
- Paket başına maliyeti minimumda tutmak

**Yaptıkları**
- L2–L4 bounded parsing
- Tenant çözümleme: `(ifindex, vlan_id) → tenant_id`
- Service allow list
- Token bucket rate-limit
- Drop reason sayaçları
- Seçili paketleri AF_XDP’ye yönlendirme

**Yapmadıkları**
- Ağır stateful logic
- L7 DPI
- Uzun süreli istatistik tutma

---

### 3.2 Data-plane (Userspace) — AF_XDP Agent (Rust)

**Sorumluluklar**
- XDP’den gelen örnek paketleri işlemek
- Daha zengin sinyal üretmek
- Kernel’i kirletmeden analiz yapmak

**Yaptıkları**
- Tenant bazlı pencere istatistikleri
- Approximate unique source estimation
- Top talkers (kısıtlı)
- Attack type sinyalleri (yol haritası)
- Control-plane’e öneriler gönderme

**Yapmadıkları**
- Tüm trafiği işlemek
- Kararları kernel yerine almak

---

### 3.3 Control-plane — Python

**Sorumluluklar**
- “Gerçek kaynağı” (rules.yaml) uygulamak
- Runtime policy yönetmek
- Operasyonel esneklik sağlamak

**Yaptıkları**
- `rules.yaml` → BPF map’lere derleme
- Tenant bazlı attack state machine
- Recovery (kademeli geri açma)
- Panic/debug bypass
- Prometheus `/metrics` endpoint
- (İleride) API / automation

**Yapmadıkları**
- Hot path paket işleme
- Kernel içinde karar verme

---

### 3.4 Observability — Prometheus & Grafana

**Sorumluluklar**
- Sistem davranışını görünür kılmak
- Operasyonel alarm üretmek
- Tenant bazlı raporlama

**Örnek metrikler**
- `afxdp_window_packets{tenant}`
- `afxdp_unique_src_estimate{tenant}`
- `afxdp_attack_state{tenant}`
- `xdp_drop_total{reason}`
- `tenant_bypass_state{tenant}`

---

## 4. Tenant modeli

ScrubX baştan **tenant-first** tasarlanmıştır.

**Tenant nedir?**
- Bir müşteri
- Bir servis grubu
- İzolasyon sınırı

**Tenant kimliği**
- XDP aşamasında: `(ifindex, vlan_id)`
- AF_XDP / control-plane: `tenant_id` (numeric)

**Tenant bazlı olan her şey**
- Rate-limit
- Attack state
- Recovery
- Panic/bypass
- Metrikler

Bir tenant’ın problemi diğerini etkilememelidir.

---

## 5. Trafik teslim modeli (ilk faz)

- Ön: **Dedicated VIP (public IP)** ScrubX üzerinde
- Arka: **WireGuard (L3 routed)** ile müşteri firewall’ına teslim

**Neden?**
- Edge router zorunluluğu yok
- L3 basit ve stabil
- Multi-tenant için uygun

VLAN/GRE/VXLAN gibi L2 çözümler sonraki fazlara bırakılmıştır.

---

## 6. Fail-safe ve operasyonel prensipler

ScrubX şu prensiplere göre çalışır:

- **Fail-safe tercih**
  - Şüphede kalınırsa PASS yerine DROP değil, kontrollü davranış
- **Panic bypass**
  - Tenant bazlı tüm filtreleri geçici kapatma
- **Kademeli recovery**
  - “Bir anda açma” yok
- **Gözlenebilirlik yoksa güven yok**
  - Her önemli karar sayaca yansır

---

## 7. Bu doküman neyin referansı?

Bu mimari:
- Kod incelemelerinde
- Yeni feature tasarımında
- Incident review’lerde
**referans nokta** olarak kabul edilir.

Bir davranış bu diyagrama uymuyorsa:
- ya doküman yanlıştır
- ya kod yanlış yerdedir

İkisi de açıkça tartışılmalıdır.
