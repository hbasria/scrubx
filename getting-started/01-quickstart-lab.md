# Getting Started – ScrubX Quickstart (Tek Makine Lab)

Bu doküman, ScrubX’i **tek bir Linux makinede** (bare-metal veya VM)
çalışır hale getirmek için minimum adımları içerir.

Amaç:
- Geliştiricinin sistemi tanıması
- Mimarinin gerçek hayatta nasıl çalıştığını görmesi
- Kod okumaya başlamadan önce “çalışan bir şey” elde edilmesi

Bu bir **lab ortamıdır**, production değildir.

---

## 0. Ön kabuller

- Linux host (Ubuntu 22.04 önerilir)
- Root erişimi
- Tek NIC (`eth0`)
- Internet bağlantısı (test için şart değil ama faydalı)

---

## 1. Donanım ve kernel gereksinimleri

### 1.1 Kernel
- Linux kernel ≥ 5.15
- CONFIG_BPF, CONFIG_XDP, CONFIG_AF_XDP aktif olmalı

Kontrol:
```bash
uname -r
```

1.2 NIC ve driver

Intel ixgbe / i40e / ice veya benzeri

Multi-queue destekli

Kontrol:
```
ethtool -i eth0
```

2. Sistem paketleri

```
apt update
apt install -y \
  clang llvm libbpf-dev \
  linux-headers-$(uname -r) \
  bpftool iproute2 ethtool \
  build-essential pkg-config \
  python3 python3-venv python3-pip \
  rustc cargo \
  prometheus
```

## 3. Repo clone ve dizin yapısı

```
git clone https://github.com/your-org/scrubx.git
cd scrubx
```

Beklenen yapı:

scrubx/
├─ xdp/
├─ afxdp/
├─ control-plane/
├─ docs/
└─ scripts/

## 4. XDP programını derleme ve yükleme

### 4.1 XDP build

```
cd xdp
make
```

Çıktı:

scrubx_xdp.o

### 4.2 XDP attach

```
ip link set dev eth0 xdp obj scrubx_xdp.o sec xdp
```

Doğrulama:
```
ip link show dev eth0
```

5. Control-plane (Python) kurulumu
5.1 Virtualenv
cd control-plane
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

5.2 Minimal rules.yaml
version: 1

defaults:
  rate_limits:
    tenant_pps: { rate: 1000000, burst: 2000000 }

tenants:
  - id: 1
    name: "lab-tenant"
    match: { ifindex: 2, vlan_id: 0 }
    block: { action: drop }

    services:
      - proto: tcp
        dst_ports: [80, 443]
        action: pass

5.3 Kuralları derle ve uygula
python cp.py compile rules.yaml
python cp.py apply


Kontrol:

bpftool map show | grep scrubx

6. AF_XDP agent (Rust)
6.1 Build
cd ../afxdp
cargo build --release

6.2 Run
sudo ./target/release/scrubx-afxdp \
  --iface eth0 \
  --queues 0-3 \
  --sampling-ppm 200

7. Prometheus ve metrikler
7.1 Control-plane metrics
cd ../control-plane
python metrics_and_policy.py


Tarayıcı:

http://localhost:9100/metrics

7.2 Prometheus scrape

/etc/prometheus/prometheus.yml içine:

scrape_configs:
  - job_name: "scrubx"
    static_configs:
      - targets: ["localhost:9100"]

systemctl restart prometheus

8. Trafik testi (basit)
apt install -y iperf3
iperf3 -s


Başka bir makineden:

iperf3 -c <SCRUBX_IP> -p 80


Prometheus’ta:

pps

drop reason

tenant metrics
görülmelidir.

9. Temizlik

XDP detach:

ip link set dev eth0 xdp off


AF_XDP durdur:

pkill scrubx-afxdp

10. Sık karşılaşılan sorunlar
XDP attach olmuyor

Driver XDP desteklemiyor olabilir

Kernel çok eski olabilir

Hiç trafik görünmüyor

VLAN ID yanlış olabilir

ifindex yanlış olabilir

Service allow list boş olabilir

Sistem yavaşladı

Sampling çok yüksek olabilir

IRQ pinning yapılmamış olabilir


