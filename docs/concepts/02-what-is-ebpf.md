# eBPF nedir?

eBPF (extended Berkeley Packet Filter), Linux kernel içinde **güvenli** ve **sınırlı** şekilde
çalışabilen küçük programlar yazmayı sağlayan bir teknolojidir.

ScrubX, eBPF’yi özellikle **XDP** aşamasında (en erken paket işleme noktası) yüksek performanslı
filtreleme ve telemetri için kullanır.

---

## eBPF’nin temel fikri

- Kernel içine “modül” yüklemek yerine, daha küçük ve kurallı programlar yüklenir.
- Bu programlar kernel event’lerine veya network datapath’lerine “hook” olabilir.
- Program yüklenirken bir **verifier (doğrulayıcı)** tarafından kontrol edilir:
  - Sonsuz döngü yok
  - Bellek erişimleri güvenli (bounds check)
  - Pointer/offset kullanımı kurallı
  - Program boyutu ve karmaşıklığı sınırları var

Sonuç: Kernel crash riskini azaltan, gözlenebilirliği yüksek bir yaklaşım.

---

## eBPF bileşenleri

### 1) Programlar
Kernel’in belirli noktalarında çalışır.
Örn: XDP programı NIC RX yolunun başında çalışır.

### 2) BPF Maps
Kernel ile userspace arasında paylaşılan veri yapılarıdır.
Örn:
- tenant_map: (ifindex, vlan_id) -> tenant_id
- service_map: (tenant_id, proto, dst_port) -> allow/limit
- drop_cnt: drop reason sayaçları (per-CPU)

Maps, ScrubX’de “kural motoru”nun veri tabanı gibidir.

### 3) Helpers
eBPF programının kernel tarafından sağlanan sınırlı fonksiyonları çağırmasıdır.
Örn:
- paket metadata erişimi
- redirect (XDP_REDIRECT)
- time/clock erişimi (bazı sınırlamalarla)

---

## Neden eBPF?

ScrubX hedefi “çok yüksek pps + tahmin edilebilir gecikme” olduğu için:

- Kernel stack’e girmeden önce drop/allow yapmak çok ucuzdur.
- Per-CPU map ile lock ihtiyacını azaltır.
- Güvenli parsing kuralları (bounded parsing) ile saldırgan trafiğe karşı dayanıklıdır.

---

## eBPF’nin sınırları (ScrubX açısından)

- Kernel içinde ağır L7 DPI yapmak doğru değil:
  - CPU maliyeti çok yüksek
  - verifier limitleri var
  - maintainability zorlaşır

Bu nedenle ScrubX:
- XDP’de L2–L4 (bounded) ve “cheap” kararlar,
- Daha pahalı analizleri (sampling ile) userspace’te AF_XDP/Rust ile yapar.

---

## eBPF güvenlik modeli (kısa)

- Program yükleme genelde root/CAP_BPF + CAP_NET_ADMIN gerektirir.
- Verifier hatalı programı yükletmez.
- Yine de “yanlış tasarım” performans ve güvenilirlik problemi yaratabilir:
  - aşırı map lookup
  - branch-heavy logic
  - büyük program / verifier limitleri

ScrubX bu nedenle hot path’i küçük tutmayı hedefler.

---

## ScrubX’de eBPF nerede?

- XDP (C): drop/allow/rate-limit + counters
- (opsiyonel) ringbuf/perf event: debug/trace (sınırlı)
- Userspace:
  - Python control-plane: map update / policy compile
  - Rust agent: sampling raporu + attack fingerprinting
