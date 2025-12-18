# AF_XDP nedir?

AF_XDP, Linux’ta XDP ile entegre çalışan, **yüksek performanslı paket I/O** sağlayan
bir userspace socket mekanizmasıdır.

ScrubX’te AF_XDP:
- XDP’nin **çok hızlı ama sınırlı** dünyası ile
- Userspace’in **esnek ama pahalı** dünyası arasında
bir köprü görevi görür.

---

## AF_XDP’nin temel fikri

- Paketler kernel network stack’e girmeden,
- XDP üzerinden doğrudan userspace’e yönlendirilebilir.
- Bu işlem **zero-copy** veya **near-zero-copy** olabilir.

Bu sayede:
- Userspace’te daha zengin analiz yapılır
- Kernel tarafı küçük ve hızlı kalır

---

## AF_XDP bileşenleri

### 1) UMEM (User Memory)
- Userspace tarafından ayrılan, paket buffer’larının bulunduğu alan
- Kernel ve userspace aynı buffer’ları paylaşır
- Frame size ve frame count performansı doğrudan etkiler

### 2) Rings
AF_XDP dört ring kullanır:

- **Fill ring**: userspace → kernel (boş buffer’lar)
- **RX ring**: kernel → userspace (gelen paketler)
- **TX ring**: userspace → kernel (gönderilecek paketler)
- **Completion ring**: kernel → userspace (TX tamamlandı)

ScrubX ilk fazda ağırlıklı olarak **RX ring** kullanır (inspection/sampling).

---

## XDP ↔ AF_XDP entegrasyonu

XDP programında:
- Belirli koşullarda `XDP_REDIRECT`
- Hedef: `xsk_map` (queue → AF_XDP socket)

Akış:
1) Paket NIC’ten gelir
2) XDP karar verir:
   - PASS → kernel stack
   - DROP → yok
   - REDIRECT → AF_XDP
3) AF_XDP agent paketi alır ve işler

---

## ScrubX’te AF_XDP ne yapar?

AF_XDP **hot path değildir**; seçili trafikle çalışır:

- Sampling ile gelen paketler
- Tenant bazlı pencere istatistikleri
- Unique source tahmini (approximate)
- Top talkers (sınırlı)
- Attack fingerprinting (SYN/UDP/reflect vs.)

Buradaki temel ilke:
> “Kernel’de pahalı iş yapma, userspace’te kontrollü yap.”

---

## Neden AF_XDP + Rust?

### AF_XDP neden?
- pcap/AF_PACKET gibi mekanizmalardan çok daha hızlı
- Kernel stack bypass
- Queue/CPU ölçeklenmesi net

### Rust neden?
- Memory safety (C’ye göre büyük avantaj)
- Yüksek performans (GC yok)
- Concurrency hatalarına karşı daha dayanıklı

ScrubX’te Rust:
- Data-plane userspace agent
- Kernel ile sık konuşan ama crash riski düşük bir katman

---

## AF_XDP’nin sınırları

- Yanlış yapılandırma (ring küçük, batch yanlış) performansı düşürür
- Çok fazla trafik redirect edilirse kernel kazanımı kaybolur
- TX path karmaşıktır (ilk fazda gerekmez)

Bu yüzden ScrubX:
- AF_XDP’yi **sampling ve analiz** için kullanır
- “Her paketi userspace’e al” yaklaşımından kaçınır

---

## AF_XDP ne değildir?

- Genel amaçlı bir IDS motoru değildir
- DPI/regex ağırlıklı analiz için tasarlanmamıştır
- XDP’nin yerini almaz; onu tamamlar

---

## ScrubX mimarisindeki yeri

NIC
└─ XDP (C)
├─ DROP / PASS
└─ REDIRECT (sampling)
↓
AF_XDP (Rust)
├─ stats
├─ attack signals
└─ recommendations


Bu ayrım, ScrubX’in hem hızlı hem sürdürülebilir olmasını sağlar.
