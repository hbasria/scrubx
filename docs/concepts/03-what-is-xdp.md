# XDP nedir?

XDP (eXpress Data Path), Linux’ta paketlerin **en erken** işlendiği noktalardan biridir.
NIC sürücüsü, paketleri kernel network stack’e vermeden önce XDP programını çalıştırabilir.

ScrubX’in performans hedefleri için XDP temel taşıdır:
- En erken noktada kötü trafiği düşür
- Kernel stack’e sadece “temiz/izinli” trafik girsin
- Telemetriyi en düşük overhead ile üret

---

## XDP nerede çalışır?

Basit akış:

NIC RX
  -> driver
     -> XDP program (eBPF)
        -> PASS / DROP / REDIRECT ...
           -> (PASS ise) normal kernel stack

Bu, firewall/iptables/nft gibi mekanizmalardan **daha önce** demektir.

---

## XDP dönüş değerleri (ScrubX açısından)

- `XDP_PASS`
  - Paket normal kernel stack’e girer.
  - “Model-1” yaklaşımımızda temiz trafik böyle taşınır.

- `XDP_DROP`
  - Paket kernel stack’e hiç girmez.
  - DDoS kesmenin en ucuz yolu.

- `XDP_REDIRECT`
  - Paket başka bir interface’e veya AF_XDP socket’e yönlendirilir.
  - ScrubX bunu **sampling/inspection** için kullanır.

- `XDP_ABORTED`
  - Hata/debug amaçlı (prod’da kaçınılır).

---

## ScrubX XDP’de ne yapar?

XDP programı “bounded parsing” ile L2–L4 seviyesinde hızlı kontroller yapar:

1) Malformed kontrol
- Paket boyu, header length, VLAN tag sınırları
- “Adversarial traffic” altında crash olmayacak şekilde

2) Tenant çözümleme
- (ifindex, vlan_id) -> tenant_id (tenant_map)
- Tenant bulunamazsa drop veya özel aksiyon

3) Service allow
- (tenant_id, proto, dst_port) ile izin kontrolü (service_map)

4) Rate limit (token bucket)
- Tenant bazlı veya tenant+service bazlı
- Drop reason counters

5) Sampling / Redirect
- Attack tespiti için sınırlı paket örnekleme
- `XDP_REDIRECT` ile AF_XDP’ye gönderme

---

## XDP neden seçildi?

### Performans
- Kernel stack’e girmeden karar: en düşük overhead
- 10Mpps+ hedeflerde “fark yaratan” nokta budur

### Güvenlik ve dayanıklılık
- Bounded parsing + verifier kuralları
- Saldırganın crafted packet’leriyle kernel’i bozma riskini azaltır

### Gözlenebilirlik
- Per-CPU counters
- Drop reason metrikleri

---

## XDP’nin sınırları

- Büyük stateful logic (conntrack) XDP’de pahalıdır.
- Ağır L7 parsing/DPI XDP için uygun değildir.
- Büyük/karmaşık program verifier limitlerine takılabilir.

ScrubX bu yüzden:
- XDP’de hızlı ve küçük kararlar,
- Derin analizleri userspace’te (AF_XDP/Rust) yapar.

---

## “ScrubX XDP bir firewall mıdır?”

Hayır.
ScrubX XDP, bir **high-speed stateless scrubbing layer** gibi davranır:
- DDoS, malformed, rate-limit, allow-list
- Temiz trafiği firewall’a/servise bırakır

Stateful firewall/IPS ihtiyaçları varsa ScrubX’in arkasında konumlandırılır.

---

## Sık sorulanlar

### XDP ile her şeyi engelleyebilir miyim?
Hayır. XDP çok hızlıdır ama “her sorunu” çözmek için tasarlanmamıştır.
L7 uygulama saldırıları için ayrı katmanlar gerekir.

### XDP drop “temiz trafik”i yanlışlıkla düşürür mü?
Kural hatası varsa evet. Bu yüzden:
- fail-safe prensibi
- bypass/panic modları
- kademeli rollout (canary)
ScrubX operasyon dokümanlarında yer alır.
