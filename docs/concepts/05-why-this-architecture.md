# Neden bu mimari?

ScrubX mimarisi “tek bir teknolojiyle her şeyi yapalım” yaklaşımını bilinçli olarak reddeder.
Bunun yerine **katmanlı ve amaç odaklı** bir tasarım benimser.

---

## Temel hedefler

- ≥10Mpps seviyelerinde çalışabilmek
- Yük altında bile öngörülebilir gecikme
- Adversarial trafiğe karşı dayanıklılık
- Operasyonel olarak debug edilebilirlik
- Uzun vadede sürdürülebilir kod tabanı

---

## Neden tek parça firewall değil?

Klasik stateful firewall/IPS çözümleri:
- Conntrack ve state ile ölçeklenir
- Paket başına maliyet yüksektir
- DDoS gibi durumlarda ilk düşen bileşenlerdir

ScrubX:
- Stateful firewall’ın yerine geçmez
- Onu **koruyan** ve **yükünü azaltan** bir katman olur

---

## Katmanlı yaklaşım

### 1) XDP (Kernel, C)
- En erken karar noktası
- En ucuz drop
- Bounded parsing
- Minimal state

### 2) AF_XDP (Userspace, Rust)
- Daha zengin sinyal üretimi
- Sampling ile çalışır
- Kernel’i kirletmez

### 3) Control-plane (Python)
- Kuralların kaynağı (rules.yaml)
- Runtime state machine
- Recovery, panic, policy updates
- Prometheus exporter

Her katman **kendi güçlü olduğu işi** yapar.

---

## Neden C + Rust + Python birlikte?

Bu bilinçli bir seçimdir:

- **C (XDP)**  
  - Verifier ekosistemi
  - Kernel uyumu
  - En düşük overhead

- **Rust (AF_XDP)**  
  - Memory safety
  - Yüksek performans
  - Uzun vadeli bakım kolaylığı

- **Python (Control-plane)**  
  - Hızlı geliştirme
  - YAML/JSON işleme
  - Operasyonel esneklik

“Her şeyi tek dilde yazalım” yaklaşımı bu ölçekte pratik değildir.

---

## Neden tenant-first tasarım?

ScrubX baştan itibaren **tenant-aware** tasarlanmıştır:

- Tenant = müşteri, servis, izolasyon sınırı
- Rate-limit, attack state, bypass tenant bazlıdır
- Bir tenant’ın problemi diğerini etkilemez

Bu, datacenter ve service-provider ortamları için kritiktir.

---

## Neden WireGuard handoff?

- Basit
- Güvenli
- L3 routed teslim
- Multi-tenant için uygun

VLAN/GRE/VXLAN gibi mekanizmalar daha sonra eklenebilir.
MVP için gereksiz karmaşa yaratılmaz.

---

## Alternatifler ve neden seçilmediler

### DPDK
- Çok hızlı
- Ama kernel bypass tamamen
- Operasyon ve debug maliyeti yüksek
- “Kernel stack’e PASS” modeli zor

### nftables/iptables
- Yönetimi kolay
- Ama 10Mpps+ hedeflerde yetersiz

### Tam proxy/CDN modeli
- L7 gücü yüksek
- Ama ürün bambaşka yere evrilir

ScrubX bilinçli olarak **L2–L4 ağırlıklı scrubbing** ürünüdür.

---

## Bu mimarinin bedeli

- Öğrenme eğrisi yüksektir
- eBPF/XDP bilgisi gerekir
- Debug “tcpdump”tan daha karmaşıktır

Bu dokümantasyon setinin amacı,
bu bedeli **paylaşılabilir bilgiye** dönüştürmektir.
