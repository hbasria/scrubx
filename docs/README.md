# ScrubX

ScrubX, datacenter ortamında internetten gelen trafiği **yük altında dayanıklı** şekilde
(L2–L4 ağırlıklı) analiz edip **temiz trafik** olarak müşterilere teslim etmeyi hedefleyen
tenant-aware bir XDP/AF_XDP tabanlı “clean traffic gateway” projesidir.

## Proje ne yapar?

- Çok yüksek paket oranlarında (≥10Mpps hedef) **erken aşamada** (XDP) aşağıdakileri yapar:
  - Malformed / invalid paketleri düşürür
  - Tenant + service allow list uygular
  - Rate-limit (token bucket) uygular
  - Drop reason sayaçları üretir

- Seçili trafiği (sampling/redirect) AF_XDP üzerinden userspace’e alır:
  - Tenant bazlı pencere istatistikleri (pps/bytes)
  - Unique source tahmini
  - Top talkers (kısıtlı)
  - Attack score ve otomatik öneriler

- Control-plane (Python):
  - `rules.yaml` → BPF map’lere derler ve uygular
  - Tenant bazlı recovery (kademeli geri açma) uygular
  - Tenant bazlı panic/debug bypass modu uygular
  - Prometheus `/metrics` endpoint’i sunar

## Proje ne değildir?

- Tam teşekküllü stateful firewall değildir (conntrack/IPS yerine geçmez).
- L7 DPI/regex tabanlı ağır analiz yapmayı hedeflemez (maliyetli ve riskli).
- Stealth interception / credential theft / kötüye kullanım amaçlı tasarlanmamıştır.

## Bileşenler

- Data-plane (kernel):
  - XDP (C): en hızlı drop/allow/rate-limit
- Data-plane (userspace):
  - AF_XDP agent (Rust): sampling + istatistik + attack fingerprinting (yol haritası)
- Control-plane:
  - Python: rules.yaml derleme, runtime policy, prometheus exporter

## Hızlı başlangıç

- `docs/getting-started/01-quickstart-lab.md` dosyasına bakın.

## Dokümanlar

- Kavramlar: `docs/concepts/`
- Mimari: `docs/architecture/`
- Konfigürasyon: `docs/configuration/`
- Operasyon: `docs/operations/`

docs/
├─ README.md                     # 60 saniyede proje: ne, neden, nasıl
├─ getting-started/
│  ├─ 00-prerequisites.md        # donanım, kernel, NIC, paketler
│  ├─ 01-quickstart-lab.md        # tek makinede PoC (XDP + Python + Rust)
│  ├─ 02-traffic-generator.md     # pktgen/TRex ile test
│  └─ 03-metrics-grafana.md       # Prometheus scrape + Grafana import
├─ concepts/
│  ├─ 01-osi-layers-l1-l7.md      # L1–L7 nedir, hangi katmanda ne olur
│  ├─ 02-what-is-ebpf.md          # eBPF nedir, verifier, map, program tipi
│  ├─ 03-what-is-xdp.md           # XDP nedir, PASS/DROP/REDIRECT, trade-off
│  ├─ 04-what-is-af-xdp.md        # AF_XDP nedir, UMEM, rings, zero-copy
│  ├─ 05-why-this-architecture.md # neden bu teknoloji seçildi, alternatifler
│  └─ 06-threat-model.md          # saldırı modeli, adversarial trafik, sınırlar
├─ architecture/
│  ├─ 01-overview.md              # bileşenler, dataflow diyagramı
│  ├─ 02-data-plane.md            # XDP + AF_XDP dataplane detayları
│  ├─ 03-control-plane.md         # Python policy, map updates, runtime state
│  ├─ 04-tenancy-model.md         # tenant kimliği, VLAN/WG/VIP kavramı
│  └─ 05-observability.md         # metrikler, drop reasons, tracing
├─ configuration/
│  ├─ rules.yaml.md               # rules.yaml şeması + örnekler
│  ├─ tuning.md                   # NIC/IRQ/NUMA tuning (komutlarla)
│  └─ deployment-modes.md         # L2/L3 handoff, WG, (sonra GRE) seçenekleri
├─ operations/
│  ├─ runbooks.md                 # attack anında ne yapılır
│  ├─ panic-bypass.md             # tenant bypass ne zaman, riskleri
│  ├─ recovery.md                 # recovery ramp mantığı
│  └─ troubleshooting.md          # en sık hatalar, check komutları
├─ development/
│  ├─ repo-tour.md                # repo haritası (llms.txt benzeri)
│  ├─ build.md                    # build + CI + style
│  ├─ testing.md                  # unit/integration/load test
│  └─ contributing.md             # PR kuralları
└─ glossary.md                    # terimler sözlüğü (LRO/GRO/RSS/VRF vb.)


## Lisans / Güvenlik

Bu proje savunma amaçlıdır. Katkı verirken `docs/operations/panic-bypass.md` ve
`docs/concepts/06-threat-model.md` dokümanlarına uyun.


