# ICMP Ping Scanları

ICMP (Internet Control Message Protocol), IP ağlarında hata ve kontrol mesajlarını taşıyan protokoldür. Bildiğimiz `ping` komutu ICMP'nin Echo mesajını kullanır. Host discovery'de ICMP'nin üç farklı istek türü kullanılır. Bunların hepsinde mantık aynıdır: istek gönderilir, cevap gelirse host ayaktadır.

---

## ICMP mesaj türleri

| İstek | Type | Cevap | Type | Nmap |
|-------|------|-------|------|------|
| Echo Request | 8 | Echo Reply | 0 | `-PE` |
| Timestamp Request | 13 | Timestamp Reply | 14 | `-PP` |
| Address Mask Request | 17 | Address Mask Reply | 18 | `-PM` |

Bu tabloda istek-cevap tip numaralarını birlikte bilmek önemlidir. CEH'te "Type 13 gönderildi, ne beklenir?" gibi sorular çıkabilir.

---

## ICMP Echo Ping

En klasik yöntemdir. Hedefe **Echo Request (Type 8)** gönderilir. Host ayaktaysa **Echo Reply (Type 0)** ile cevap verir.

```bash
nmap -sn -PE 10.10.10.10
hping3 -1 -c 1 10.10.10.10
ping -c 1 10.10.10.10
```

Dezavantajı: en bilinen yöntem olduğu için ICMP Echo, firewall'larda en sık engellenen pakettir. Windows'un varsayılan firewall'u da Echo Request'e cevap vermez.

---

## ICMP Echo Ping Sweep

Echo ping'in tek bir host yerine **bir IP aralığının tamamına** uygulanmasıdır. Sonuçta aralıktaki canlı hostların listesi çıkar.

```bash
nmap -sn -PE 10.10.10.0/24
nmap -sn -PE 10.10.10.1-100
```

Bash ile araçsız bir sweep:

```bash
for i in $(seq 1 254); do ping -c 1 -W 1 10.10.10.$i | grep "bytes from" & done; wait
```

Angry IP Scanner, SolarWinds Ping Sweep, Advanced IP Scanner gibi GUI araçları da aynı işi yapar.

---

## ICMP Echo Ping (Broadcast)

Tek tek hostlara değil, ağın **broadcast adresine** (ör. `10.10.10.255`) tek bir Echo Request gönderilir. Bu yöntemde ağdaki tüm hostların cevap vermesi beklenir. Pratikte güvenilir değildir:

- **UNIX/Linux** sistemler broadcast ping'e cevap verebilir.
- **Windows** sistemler broadcast ping'i görmezden gelir.
- Modern router'lar **directed broadcast**'i varsayılan olarak engeller (Smurf saldırısına karşı).

```bash
ping -b 10.10.10.255
```

---

## ICMP Timestamp Ping

Hedefe **Timestamp Request (Type 13)** gönderilir. Host, saat bilgisini içeren **Timestamp Reply (Type 14)** ile cevap verir. Bu mesaj aslında iki sistem arasında zaman senkronizasyonu için tasarlanmıştır. Bazı yöneticiler sadece Echo'yu engellediğinden, Timestamp isteği firewall'dan geçebilir.

```bash
nmap -sn -PP 10.10.10.10
hping3 -1 --icmp-ts -c 1 10.10.10.10
```

---

## ICMP Address Mask Ping

Hedefe **Address Mask Request (Type 17)** gönderilir. Host, ağın subnet maskesini içeren **Address Mask Reply (Type 18)** ile cevap verir. Bu da Echo engellendiğinde kullanılan alternatif bir yöntemdir. Ancak modern işletim sistemlerinin çoğu bu isteğe cevap vermez, bu yüzden sonuç alma ihtimali düşüktür.

```bash
nmap -sn -PM 10.10.10.10
hping3 -1 --icmp-addr -c 1 10.10.10.10
```

---

## Wireshark'ta görünümü

```
