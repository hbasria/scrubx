# rules.yaml – Kural Tanımı ve Semantiği

`rules.yaml`, ScrubX’te **niyetin (intent)** tanımlandığı tek dosyadır.
Sistemin nasıl davranacağını **tamamıyla** bu dosya belirler.

Bu doküman:
- Kuralların **ne anlama geldiğini**
- Hangi alanın **ne işe yaradığını**
- Doğru ve yanlış kullanım örneklerini
açıklar.

---

## 1. Genel prensipler

- rules.yaml **deklaratiftir**
- Sırası önemli değildir
- Runtime state bu dosyadan **tahmin edilmez**
- Control-plane bu dosyayı **derler**, yorumlamaz

> Eğer bir davranış rules.yaml’da tanımlı değilse, ScrubX onu yapmaz.

---

## 2. Üst seviye yapı

```yaml
version: 1

defaults:
  ...

tenants:
  - id: <int>
    ...

version

- Şema versiyonu
- Gelecekte backward compatibility için kullanılır

version

Şema versiyonu

Gelecekte backward compatibility için kullanılır


3.2 Attack detection
defaults:
  attack_detection:
    pps_threshold: 5_000_000
    unique_threshold: 200_000
    syn_ratio_threshold: 0.90
    score_trigger: 0.60
    latch_sec: 10

Alan	Anlam
pps_threshold	Paket/saniye eşiği
unique_threshold	Unique source tahmini
syn_ratio_threshold	TCP SYN oranı
score_trigger	Attack kararı için skor
latch_sec	Attack bitince recovery’ye geçme gecikmesi


3.3 Recovery
defaults:
  recovery:
    tick_sec: 2
    step: 0.10
    min_scale: 0.50
    max_scale: 1.00


ATTACK → RECOVERY geçişi

Limiter kademeli açılır

Ani “tam açılma” yoktur

3.4 Sampling
defaults:
  sample:
    base_ppm: 200
    on_attack_ppm: 5000


Normal durumda düşük sampling

Attack’ta daha fazla sinyal

4. Tenant tanımı

Her tenant tamamen izole bir policy alanıdır.

- id: 12
  name: "customer-a"
  match:
    ifindex: 2
    vlan_id: 120

match

(ifindex, vlan_id) → tenant_id

VLAN yoksa vlan_id: 0

Yanlış ifindex en sık yapılan hatadır.

5. Panic / debug bypass
panic:
  enabled: false


true ise tenant başlangıçta bypass olur

Runtime’da HTTP ile açılıp kapatılabilir

Panic ne yapar?

Service allow atlanır

Rate-limit atlanır

Sampling kapatılır

Panic = “bu tenant için ScrubX yokmuş gibi davran”

6. Tenant override alanları

Tenant, defaults’u override edebilir:

attack_detection:
  pps_threshold: 3_000_000

recovery:
  step: 0.05

tenant_pps:
  rate: 4_000_000
  burst: 8_000_000


Override edilmezse defaults geçerlidir.

7. block davranışı
block:
  action: drop


Tenant’a ait ama service eşleşmesi olmayan trafik

drop veya pass

Önerilen: drop

8. services bölümü

Tenant’ın expose ettiği servisler.

services:
  - proto: tcp
    dst_ports: [443, 8443]
    action: pass
    rate_limit:
      rate: 2_000_000
      burst: 4_000_000

proto

tcp, udp, icmp

dst_ports

Liste halinde

Port range YAML’da yazılmaz (expand edilir)

action

pass veya drop

rate_limit (opsiyonel)

Service bazlı limiter

Tenant limiter’dan önce uygulanır

9. Kuralların değerlendirme sırası (önemli)

XDP’de değerlendirme sırası sabittir:

Malformed

Tenant match

Panic bypass

Service allow

Rate-limit

Sampling

PASS / DROP

rules.yaml sırası bunu değiştirmez.

10. Anti-pattern’ler (yapılmaması gerekenler)
❌ Çok geniş service allow
dst_ports: [1-65535]   # YOK

❌ Attack threshold = 0
pps_threshold: 0       # Attack always on

❌ Panic’i kalıcı çözüm gibi kullanmak
panic:
  enabled: true        # PROD’da kalıcı olmaz

❌ Çok agresif sampling
on_attack_ppm: 50000   # Kernel kazancı kaybolur

11. Güvenlik ve operasyon notları

rules.yaml değişikliği incident yaratabilir

CI’de validate edilmelidir

Canary tenant ile test önerilir

Panic açma/kapatma audit edilmelidir

12. Bu doküman neyin referansı?

rules.yaml yazan herkesin

code review yapan herkesin

incident sonrası “neden oldu?” diyen herkesin

tek referans noktasıdır.