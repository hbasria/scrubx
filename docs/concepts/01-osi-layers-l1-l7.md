# L1–L7 nedir? Hangi katmanda ne trafik geçer?

Bu doküman, ScrubX ekibindeki developer, network ve security rollerinin aynı dili konuşması için
L1–L7 katmanlarını pratik örneklerle özetler.

## L1 — Physical (Fiziksel)
- Kablo, optik, elektriksel sinyal, link up/down
- Hatalar: CRC, link flap

## L2 — Data Link
- Ethernet frame, MAC adresi, VLAN (802.1Q), QinQ
- Broadcast/ARP, STP vb.

## L3 — Network
- IPv4/IPv6, routing, TTL/Hop limit
- ICMP, fragmentation (IPv4), extension headers (IPv6)

## L4 — Transport
- TCP/UDP, portlar, SYN/ACK/FIN, MTU etkileri
- DDoS tipleri çoğunlukla L3/L4’te yoğunlaşır

## L5–L7 — Session/Presentation/Application (Pratikte “L7”)
- TLS SNI, HTTP Host header, gRPC, DNS query isimleri vb.
- Bu katmanlar pahalıdır; ScrubX varsayılan olarak L2–L4 ağırlıklı çalışır.

## ScrubX bu katmanlarda ne yapar?
- XDP: L2–L4 bounded parsing + policy
- AF_XDP: sınırlı L7 metadata (yol haritası: TLS SNI/HTTP Host “metadata only”)
