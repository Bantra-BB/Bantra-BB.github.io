# Host Discovery Nedir

Host discovery (canlı host keşfi), taranacak ağda **hangi IP adreslerinin gerçekten aktif olduğunu** bulma adımıdır. Bir `/24` ağda 254 olası adres vardır ama bunların belki yalnızca 20 tanesinde bir cihaz çalışıyordur. Port taramasını 254 adrese değil bu 20 hosta yapmak hem zamanı ciddi ölçüde kısaltır hem de üretilen trafiği, yani iz bırakma ihtimalini azaltır.

Mantık basittir: hedefe cevap vermesi beklenen bir paket gönderilir. Herhangi bir cevap gelirse host ayaktadır. Teknikler arasındaki fark, **hangi protokolle ve hangi paketle** sorulduğudur. Bu seçim de ağdaki firewall kurallarına göre yapılır.

---

## Neden tek bir yöntem yetmez?

Klasik "ping" (ICMP Echo) en bilinen yöntemdir ama birçok ağda firewall tarafından engellenir. ICMP'nin kapalı olması hostun kapalı olduğu anlamına gelmez. Bu yüzden farklı protokollerle soran alternatif teknikler vardır:

| Teknik | Protokol | Nmap | Ne zaman işe yarar |
|--------|----------|------|-------------------|
| ARP Ping | ARP (Katman 2) | `-PR` | Aynı yerel ağdaki hostlar, en güvenilir yöntem |
| UDP Ping | UDP | `-PU` | Sadece TCP'yi filtreleyen firewall'lar |
| ICMP Echo Ping | ICMP Type 8 | `-PE` | ICMP'nin açık olduğu ağlar |
| ICMP Timestamp Ping | ICMP Type 13 | `-PP` | Sadece Echo'nun engellendiği ağlar |
| ICMP Address Mask Ping | ICMP Type 17 | `-PM` | Sadece Echo'nun engellendiği ağlar |
| TCP SYN Ping | TCP SYN | `-PS` | ICMP kapalı, belirli TCP portları açık |
| TCP ACK Ping | TCP ACK | `-PA` | Sadece SYN'i engelleyen stateless firewall'lar |
| IP Protocol Ping | Ham IP | `-PO` | Farklı IP protokollerine izin veren ağlar |

---

## Nmap'te host discovery nasıl çalışır?

Nmap, port taramasından önce varsayılan olarak bir host discovery adımı çalıştırır. Bu adımda ne gönderildiği, nerede olduğuna ve yetkine göre değişir:

- **Yerel ağdaysan (aynı Ethernet segmenti):** ARP isteği gönderir (`-PR`). Bunu sen belirtmesen bile yapar.
- **Uzak ağdaysan ve root/admin isen:** ICMP Echo, TCP SYN (port 443), TCP ACK (port 80) ve ICMP Timestamp paketlerini birlikte gönderir.
- **Yetkisiz kullanıcıysan:** Raw paket oluşturamadığı için 80 ve 443 portlarına normal TCP bağlantısı (`connect()`) dener.

Host discovery ile ilgili iki temel bayrak:

```bash
nmap -sn 10.10.10.0/24      # sadece host discovery, port taraması yapma (ping scan)
nmap -Pn 10.10.10.10        # host discovery'yi atla, hostu ayakta kabul edip doğrudan port tara
```

> **Kritik nokta:** `-Pn`, hedef ping'e cevap vermiyorsa ama ayakta olduğunu biliyorsan (ör. Windows firewall'u ICMP'yi engelliyorsa) kullanılır. Nmap aksi halde hostu "down" sayıp hiç taramaz.

---

## Ping sweep

Tek bir hostu değil, bir **IP aralığının tamamını** sırayla yoklayıp canlı olanları listelemeye **ping sweep** denir. Yukarıdaki tekniklerin hepsi sweep olarak uygulanabilir. Örneğin `nmap -sn -PE 10.10.10.0/24`, ICMP Echo ile bir ping sweep'tir. Sweep sonucunda elde edilen canlı host listesi, port taramasının girdisi olur.

---

## Özet

- Host discovery, port taramasından önce **canlı IP'leri** bulma adımıdır. Taramayı hızlandırır ve gürültüyü azaltır.
- ICMP'ye cevap gelmemesi hostun kapalı olduğunu göstermez. Bu yüzden ARP, UDP, TCP ve IP protokolü tabanlı alternatifler vardır.
