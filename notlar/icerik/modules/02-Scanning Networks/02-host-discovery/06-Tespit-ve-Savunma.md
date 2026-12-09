# Host Discovery — Tespit ve Savunma

Host discovery'yi tamamen engellemek mümkün değildir. Ağda hizmet veren bir sistem bir şekilde cevap vermek zorundadır. Savunmanın amacı, keşfi **zorlaştırmak**, ortaya çıkan bilgiyi **azaltmak** ve keşif denemelerini **erken fark etmektir**. Host discovery çoğu saldırının ilk aktif adımı olduğu için burada yakalanan bir tarama, saldırıyı başlamadan görünür kılar.

---

## Tespit: taramanın izleri

Her ping tekniği ağda kendine özgü bir desen bırakır:

| Teknik | Tipik iz |
|--------|----------|
| ARP sweep | Tek bir MAC'ten sıralı IP'lere kısa sürede yoğun ARP Request |
| ICMP sweep | Tek kaynaktan çok sayıda hosta Echo / Timestamp / Address Mask isteği |
| UDP ping | Yüksek ve kullanılmayan portlara (ör. **40125**) UDP paketleri, ardından çok sayıda ICMP Port Unreachable |
| TCP SYN ping | Birçok hostun aynı portuna (80/443) gelen, tamamlanmayan SYN'ler |
| TCP ACK ping | Kayıtlı bir oturuma ait olmayan, beklenmedik ACK paketleri |
| IP protocol ping | IGMP, IP-in-IP gibi normalde görülmeyen protokollerde paketler |

**Wireshark filtreleri:**
```
arp.opcode == 1
icmp.type == 8 || icmp.type == 13 || icmp.type == 17
udp.dstport == 40125
icmp.type == 3 && (icmp.code == 2 || icmp.code == 3)
```

**Snort kuralı örneği (ICMP sweep tespiti):**
```
alert icmp any any -> $HOME_NET any (msg:"Olasi ICMP Ping Sweep"; itype:8; detection_filter:track by_src, count 20, seconds 10; sid:1000001; rev:1;)
```

Bu kural, aynı kaynaktan 10 saniye içinde 20'den fazla Echo Request geldiğinde alarm üretir.

---

## Tespit araçları

- **IDS/IPS (Snort, Suricata, Zeek):** Ping sweep ve port tarama desenlerini imza ve eşik değerleriyle yakalar.
- **arpwatch / XArp:** ARP trafiğini izler. Olağandışı ARP yoğunluğunu ve yeni MAC-IP eşleşmelerini bildirir.
- **Firewall logları + SIEM:** Tek kaynaktan çok sayıda hedefe giden reddedilmiş paketleri korele ederek tarama olarak işaretler.
- **Honeypot / darknet IP'ler:** Ağda hiç kullanılmayan IP'lere gelen her paket şüphelidir. Sweep yapan bir saldırgan bu adreslere de dokunur ve kendini ele verir.

---

## Savunma önlemleri

**ICMP'yi sınırla:**
- Dış ağdan gelen **Echo (8), Timestamp (13) ve Address Mask (17)** isteklerini perimeter firewall'da engelle.
- ICMP'yi tamamen kapatma. **Type 3 Code 4 (Fragmentation Needed)** gibi mesajlar Path MTU Discovery için gereklidir. Tamamen kapatmak bağlantı sorunlarına yol açar.
- İç ağda ICMP'ye izin veriyorsan, hız sınırı (rate limiting) uygula.

**Firewall yapılandırması:**
- **Stateful firewall** kullan. Kayıtlı bir oturuma ait olmayan ACK paketleri düşürülür ve ACK ping işe yaramaz.
- Varsayılan politika olarak "deny all" uygula. Yalnızca gerçekten gereken port ve protokollere izin ver. IGMP, IP-in-IP gibi kullanılmayan protokolleri engelle.
- Kapalı portlara gelen paketlerde RST veya ICMP Unreachable göndermek yerine paketi sessizce düşür (**drop**, reject değil). Bu, UDP ve IP protocol ping'in dayandığı hata mesajlarını ortadan kaldırır.

**Ağ cihazları:**
- Router'larda **directed broadcast**'i kapat (`no ip directed-broadcast`). Bu, broadcast ping'i ve Smurf saldırısını engeller.
- Switch'lerde **Dynamic ARP Inspection (DAI)** ve port güvenliği kullan.
- Ağı **segmentlere** böl (VLAN). ARP taraması yalnızca saldırganın bulunduğu segmenti görebilir.

**Ingress / egress filtreleme:**
- Dışarıdan gelen ve kaynak IP'si iç ağa ait görünen paketleri engelle (spoofing'e karşı).
- İç ağdan dışarıya çıkan ICMP hata mesajlarını sınırla.

---

## Özet

- Keşfi tamamen engellemek mümkün değildir. Hedef, **zorlaştırmak ve erken fark etmektir**.
- Her teknik kendine özgü bir iz bırakır: yoğun ARP/ICMP, port 40125'e UDP, beklenmedik ACK'ler.
- Snort/Suricata, arpwatch, SIEM korelasyonu ve darknet IP'ler başlıca tespit yollarıdır.
- ICMP isteklerini perimeter'da engelle ama ICMP'yi tamamen kapatma. **Stateful firewall** kullan, kapalı portlarda **drop** et, directed broadcast'i kapat, ağı segmentlere böl.

---

Devamı:
- [Host Discovery Nedir](00-Nedir.md)
- [IP Protocol Ping Scan](05-IP-Protocol-Ping-Scan.md)
