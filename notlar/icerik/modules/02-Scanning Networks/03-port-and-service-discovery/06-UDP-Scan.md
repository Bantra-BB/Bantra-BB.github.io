# UDP Scan

UDP scan, hedef hosttaki açık **UDP portlarını** bulmaya yönelik tekniktir. DNS (53), SNMP (161), DHCP (67/68), TFTP (69) ve NTP (123) gibi kritik servisler UDP üzerinde çalışır. Bu yüzden yalnızca TCP taraması yapmak saldırı yüzeyinin önemli bir kısmını gözden kaçırmak demektir.

---

## Nasıl çalışır?

UDP'de handshake yoktur. Tarayıcı porta bir UDP paketi gönderir ve cevaba bakar. Nmap, bilinen portlara (53, 161 vb.) o protokole uygun bir istek gönderir, diğer portlara ise boş paket yollar.

| Cevap | Yorum |
|-------|-------|
| UDP cevabı | Port **açık** |
| ICMP Port Unreachable (Type 3, Code 3) | Port **kapalı** |
| Diğer ICMP Unreachable (Type 3, Code 1, 2, 9, 10, 13) | Port **filtreli** |
| Cevap yok (tekrar denemeden sonra) | Port **açık veya filtreli** (open\|filtered) |

> **Kritik nokta:** Açık bir UDP servisi, anlamadığı boş bir pakete genellikle **cevap vermez**. Bu yüzden UDP taramasında sonuçların çoğu `open|filtered` olarak döner. Kesin sonuç için servis sürüm tespiti (`-sV`) eklenmelidir. Bu durumda Nmap porta servise özel istekler gönderir ve cevap gelirse portu `open` olarak işaretler.

---

## Neden yavaştır?

- Cevap gelmeyen her port için zaman aşımı beklenir ve paket tekrar gönderilir.
- **Linux**, ICMP hata mesajlarını varsayılan olarak saniyede yaklaşık **1** tane ile sınırlar (rate limiting). 65535 portun taranması bu yüzden saatler sürebilir.
- Windows'ta böyle bir sınır yoktur, bu yüzden Windows hedeflerde tarama çok daha hızlıdır.

Pratik çözüm, taramayı en yaygın portlarla sınırlamaktır.

---

## Uygulama

**Nmap:**
```bash
sudo nmap -sU 10.10.10.10                         # en yaygın 1000 UDP portu
sudo nmap -sU --top-ports 100 10.10.10.10         # en yaygın 100 UDP portu
sudo nmap -sU -sV -p 53,161,500 10.10.10.10       # sürüm tespitiyle kesin sonuç
sudo nmap -sS -sU -p T:22,80,U:53,161 10.10.10.10 # TCP ve UDP birlikte
```

**hping3:**
```bash
hping3 -2 -p 161 -c 1 10.10.10.10                 # ICMP Port Unreachable gelirse kapalı
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/discovery/udp_sweep   # yaygın UDP servislerini tarar
```

---

## Avantaj ve dezavantajları

| Avantaj | Dezavantaj |
|---------|-----------|
| TCP taramasının göremediği servisleri (DNS, SNMP, TFTP, NTP) ortaya çıkarır | Çok **yavaştır** (ICMP rate limiting) |
| Bazı firewall'lar UDP'yi TCP kadar sıkı filtrelemez | Sonuçlar çoğunlukla **belirsizdir** (open\|filtered) |
| | Root yetkisi gerektirir |

---

## Özet

- UDP paketi gönderilir. **UDP cevabı** → açık, **ICMP Port Unreachable** → kapalı, cevap yok → open|filtered.
- Açık UDP servisleri çoğu zaman boş pakete cevap vermez. Kesin sonuç için `-sV` eklenmelidir.
- Linux'un ICMP hız sınırı yüzünden yavaştır. `--top-ports` ile sınırlandırmak gerekir.
- Nmap'te `-sU`, hping3'te `-2`.
