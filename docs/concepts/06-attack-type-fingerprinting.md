# Attack Type Fingerprinting (Saldırı Türü Ayırt Etme)

Bu doküman, ScrubX’in farklı saldırı türlerini **hangi sinyallerle** ayırt ettiğini,
bu sinyallerin **hangi katmanda** toplandığını ve
her saldırı türü için **önerilen otomatik aksiyonları** tanımlar.

Amaç:
- “Attack var” demekten öteye geçmek
- Yanlış pozitifleri azaltmak
- Doğru saldırıya doğru tepkiyi vermek

---

## 1. Temel prensipler

- Fingerprinting **istatistiksel ve yaklaşık**tır
- Tek pakete bakarak karar verilmez
- Hot path (XDP) sade kalır
- Daha zengin sinyaller userspace’te (AF_XDP) toplanır

> ScrubX “kesin teşhis” değil, **operasyonel olarak yeterli teşhis** hedefler.

---

## 2. Sinyaller nereden gelir?

### 2.1 XDP (Kernel – L2/L4 hızlı sinyaller)

XDP’de toplanabilen sinyaller:
- PPS (paket/saniye)
- Proto dağılımı (TCP/UDP/ICMP)
- Drop reason oranları
- TCP flag bitleri (SYN, ACK, RST – sınırlı)
- Fragmentation flag (IPv4 MF)

Avantaj:
- Çok hızlı
- Her paket görülür

Dezavantaj:
- Sınırlı bağlam
- L7 yok

---

### 2.2 AF_XDP (Userspace – örnekleme ile zengin sinyaller)

AF_XDP’de toplanabilen sinyaller:
- Source IP dağılımı
- Unique source tahmini
- TCP flag oranları (SYN/ACK)
- UDP payload portları (DNS=53, NTP=123 vb.)
- Paket boyutu histogramı

Avantaj:
- Daha zengin bağlam
- Saldırı türü ayırt edilebilir

Dezavantaj:
- Sampling
- Her paketi görmez

---

## 3. Saldırı türleri ve fingerprint’leri

### 3.1 TCP SYN Flood

**Belirtiler**
- PPS çok yüksek
- TCP paket oranı yüksek
- SYN / (SYN+ACK) oranı ≈ 1.0
- ACK neredeyse yok

**Sinyaller**
- XDP: TCP + SYN sayacı
- AF_XDP: SYN ratio

**Fingerprint**
```text
pps ↑↑
tcp_ratio ↑
syn_ratio ≥ 0.9
unique_src ↑ or ↓ (botnet vs tek kaynak)

Önerilen aksiyon

Tenant/service rate-limit düşür

SYN-only rate-limit

Sampling artır

3.2 TCP ACK / Connection Flood

Belirtiler

SYN düşük ama ACK çok

Mevcut connection’ları boğma denemesi

Sinyaller

AF_XDP: ACK ratio

Paket boyutu genelde küçük

Fingerprint


pps ↑
ack_ratio ↑
syn_ratio düşük

Önerilen aksiyon

    ACK rate-limit

    Service-specific limiter

3.3 UDP Flood (Generic)

Belirtiler

    UDP oranı çok yüksek

    Tek veya çoklu port hedefi

    Payload küçük ve rastgele

Sinyaller

    XDP: UDP pps

    AF_XDP: dst_port dağılımı

Fingerprint

pps ↑
udp_ratio ↑
dst_port sabit veya dar aralık

Önerilen aksiyon

    UDP tenant limiter düşür

    Service allow dışı UDP drop

3.4 Reflection / Amplification (DNS, NTP, SSDP)

Belirtiler

    UDP

    Source port: 53 / 123 / 1900 vb.

    Source IP çok yüksek çeşitlilik

    Paket boyutları “cevap” boyutlarında

Sinyaller

    AF_XDP: src_port

    AF_XDP: packet size histogram

    Unique source çok yüksek

Fingerprint

udp_ratio ↑
src_port ∈ {53,123,1900}
unique_src ↑↑
pkt_size medium-large

Önerilen aksiyon

    Source-port based drop

    UDP rate-limit agresif

    Service allow dışı UDP tamamen kes

3.5 Fragment Flood (IPv4)

Belirtiler

    IPv4 MF flag set

    Çok küçük fragment’ler

    Reassembly hedef sistemde pahalı

Sinyaller

    XDP: IPv4 flags

    XDP: fragment sayacı

Fingerprint

fragment_ratio ↑
pps ↑

Önerilen aksiyon

    Fragment drop (tenant bazlı)

    ICMP fragmentation-needed hariç tutma (opsiyonel)

3.6 Mixed / Adaptive Attacks

Belirtiler

    Birden fazla fingerprint eşzamanlı

    Dalgalı pps

    Sampling penceresinde değişen oranlar

Yaklaşım

    Tek “attack type” etiketleme yok

    Score-based yaklaşım

Önerilen aksiyon

    Conservative limiter

    Sampling maksimum

    Operatör uyarısı

4. Attack score yaklaşımı

ScrubX şu yaklaşımı kullanır:

score =
  w1 * pps_exceeded +
  w2 * unique_exceeded +
  w3 * syn_ratio_exceeded +
  w4 * udp_ratio_exceeded

    Score ≥ threshold → ATTACK

    Fingerprint → etiket, kararın kendisi değil

    Fingerprint karar destekleyicidir, tek başına kural değildir.

5. Otomatik aksiyon matrisi (özet)
Attack Type	Rate-limit	Service filter	Sampling
SYN flood	↓↓↓	TCP-only	↑↑
ACK flood	↓↓	TCP-only	↑
UDP flood	↓↓	UDP allow	↑
Reflection	↓↓↓	src-port drop	↑↑
Fragment	DROP	fragment drop	düşük
6. Yanlış pozitif riskleri

    Flash crowd (gerçek trafik patlaması)

    Load test

    CDN edge burst

Bu yüzden:

    Recovery kademeli

    Panic bypass mevcut

    Alert’ler operatöre görünür

7. Bu doküman neyin referansı?

    AF_XDP agent logic

    Control-plane attack decision code

    Operasyonel runbook’lar

Fingerprint eklenirken:

    Yeni sinyal nereden geliyor?

    XDP mi AF_XDP mi?

    PPS maliyeti nedir?