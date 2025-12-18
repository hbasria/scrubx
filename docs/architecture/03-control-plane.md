# Control-plane Mimarisi (Policy, Recovery, Panic)

Bu doküman, ScrubX’in **control-plane** katmanını tanımlar.
Control-plane; data-plane’in (XDP + AF_XDP) nasıl davranacağını
**dolaylı ve güvenli** şekilde yöneten katmandır.

Amaç:
- Kuralların tek kaynaktan yönetilmesi
- Runtime’da kontrollü davranış değişikliği
- Operasyonel güvenlik ve geri dönüş (recovery)

---

## 1. Control-plane nedir, ne değildir?

### Control-plane nedir?
- Kuralları derler
- State machine yürütür
- Kernel BPF map’lerini günceller
- Observability sağlar

### Control-plane **ne değildir**?
- Paket başına karar vermez
- Hot path’te çalışmaz
- Kernel logic’inin yerini almaz

> Temel ilke:
> **Control-plane yavaş olabilir, data-plane asla.**

---

## 2. Tek gerçek kaynak: `rules.yaml`

ScrubX’te **tüm niyet (intent)** `rules.yaml` içindedir.

- Tenant tanımı
- Service allow list
- Rate-limit baseline’ları
- Attack threshold’ları
- Recovery parametreleri
- Panic default state

Hiçbir runtime bileşen:
- “map’ten tahmin” yapmaz
- “hard-coded default” üretmez

---

## 3. rules.yaml → compile → apply akışı

### 3.1 Compile aşaması (offline mantık)

`cp.py` şunları yapar:

1. YAML parse + validate
2. Tenant/service yapılarını normalize eder
3. Port range’lerini expand eder
4. Map entry’lerini üretir
5. Runtime policy snapshot üretir

Çıktılar:
- BPF map update listesi
- `runtime_policy.json`

Compile:
- Deterministiktir
- Tekrar çalıştırılabilir
- CI/CD’ye uygundur

---

### 3.2 Apply aşaması (kernel state update)

Apply sırasında:
- `bpftool map update` veya libbpf kullanılır
- Map’ler **atomik** şekilde güncellenir
- Kernel programı reload edilmez

Önemli:
- XDP programı **statik**
- Davranış **map’ler ile değişir**

---

## 4. Runtime policy snapshot (`runtime_policy.json`)

Bu dosya, control-plane ile AF_XDP agent arasında
**karar parametreleri köprüsüdür**.

İçerir:
- Tenant baseline limiter
- Attack detection threshold’ları
- Recovery ramp parametreleri
- Panic default state

Amaç:
- Runtime’da “map’ten geri okuma” ihtiyacını azaltmak
- Logic’i kernel’den bağımsız test edebilmek

---

## 5. Tenant state machine

Her tenant için control-plane şu state machine’i yürütür:

NORMAL
|
| attack detected
v
ATTACK
|
| latch expired
v
RECOVERY
|
| scale == 1.0
v
NORMAL


### 5.1 NORMAL
- Baseline limiter aktif
- Sampling düşük
- ATTACK flag kapalı

### 5.2 ATTACK
- Limiter scale düşürülür
- Sampling agresifleşir
- ATTACK flag set edilir

### 5.3 RECOVERY
- Kademeli olarak limiter artırılır
- Ani açılma yok
- ATTACK flag temizlenir

State değişimleri **metric olarak** dışa yansır.

---

## 6. Panic / Debug bypass

Panic, tenant bazlı **operasyonel override**’dır.

### Panic aktifken:
- Service allow
- Rate-limit
- Sampling
**atlanır**

### Panic’in amacı:
- Yanlış kuralı hızlıca devre dışı bırakmak
- Debug sırasında “filtre mi bozdu?” sorusuna cevap almak

### Panic ne zaman kullanılmaz?
- Uzun süreli açık bırakılmaz
- Attack altında default çözüm değildir

Panic durumu:
- `tenant_cfg.flags`
- Prometheus `tenant_bypass_state`
ile izlenir.

---

## 7. Control-plane → Kernel etkileşimi

Control-plane kernel ile **sadece map’ler üzerinden** konuşur.

Yapabildikleri:
- Tenant/service ekleme-silme
- Rate-limit değerlerini güncelleme
- Flag set/clear (ATTACK, BYPASS)

Yapamadıkları:
- Program flow değiştirme
- Verifier kurallarını aşma
- Hot path’e yeni branch ekleme

Bu sınır, güvenlik ve stabilite için kritiktir.

---

## 8. Control-plane → AF_XDP etkileşimi

- AF_XDP agent UDP/IPC ile pencere raporu gönderir
- Control-plane raporu yorumlar
- Karar alır
- Map’leri günceller

AF_XDP:
- Karar önerir
- Control-plane karar verir

---

## 9. Observability ve audit

Control-plane:
- Prometheus `/metrics`
- Runtime state export
- Panic toggle log’ları

Önemli prensip:
> “Operasyonel override her zaman izlenebilir olmalı.”

---

## 10. Failure senaryoları

### Control-plane ölürse:
- XDP çalışmaya devam eder
- Son uygulanan kurallar geçerli kalır
- Panic otomatik açılmaz

### AF_XDP ölürse:
- Sampling durur
- Attack detection zayıflar
- Trafik kesilmez

Bu tasarım **fail-open değil, fail-stable**’dır.

---

## 11. Bu doküman neyin sözleşmesi?

- rules.yaml semantics
- Tenant lifecycle
- Recovery & panic davranışı

Bu doküman değişirse:
- code review zorunludur
- operasyonel etkiler değerlendirilir
