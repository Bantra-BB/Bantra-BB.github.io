# UDP Ping Scan

UDP ping scan, hedefe **UDP paketi** gönderip gelen cevaba göre hostun ayakta olup olmadığını anlayan tekniktir. Firewall'ların bir kısmı TCP ve ICMP'yi sıkı şekilde filtreleyip UDP'yi gözden kaçırdığı için bu yöntem, diğer ping türlerinin sonuç vermediği ortamlarda işe yarar.

---

## Nasıl çalışır?

Nmap varsayılan olarak UDP paketini **40125** numaralı porta gönderir. Bu port bilinçli olarak seçilmiştir: üzerinde servis çalışma ihtimali çok düşüktür. Böylece port büyük olasılıkla kapalıdır ve kapalı UDP portu bir hata mesajıyla cevap verir. Yani tarama, kapalı portun "konuşkanlığından" yararlanır.

| Cevap | Yorum |
|-------|-------|
| ICMP Port Unreachable (Type 3, Code 3) | Port kapalı ama **host ayakta** |
| UDP cevabı | Port açık, **host ayakta** |
| ICMP Host/Network Unreachable, TTL Exceeded | Host **ulaşılamaz / kapalı** |
| Cevap yok | Host kapalı **veya** paket filtrelendi (belirsiz) |

> **Kritik nokta:** Bu teknikte "Port Unreachable" hatası **iyi haberdir**. Hatayı gönderen bir sistem varsa, o IP'de canlı bir host var demektir.

---

## Uygulama

**Nmap:**
```bash
nmap -sn -PU 10.10.10.10                   # varsayılan port 40125
nmap -sn -PU53,161 10.10.10.0/24           # belirli portlar (DNS, SNMP)
```

Bilinen bir UDP servisinin portu verilirse (ör. DNS için 53), açık porttan gelecek UDP cevabı da hostun ayakta olduğunu gösterir.

**hping3:**
```bash
hping3 -2 -p 40125 -c 1 10.10.10.10
```

Cevap olarak `ICMP Port Unreachable` dönerse host ayaktadır.

---

## Avantaj ve dezavantajları

| Avantaj | Dezavantaj |
|---------|-----------|
| Sadece TCP'yi filtreleyen firewall'ları atlatabilir | Cevap gelmemesi belirsizdir (kapalı mı, filtreli mi?) |
| Kapalı port bile hostu ele verir | ICMP çıkışını engelleyen hostlarda sonuç vermez |
| | Linux, ICMP hata mesajlarını hız sınırına (rate limit) tabi tutar; tarama yavaşlar |

---

## Wireshark'ta görünümü

```
udp.dstport == 40125                       # Nmap'in varsayılan UDP ping portu
icmp.type == 3 && icmp.code == 3           # Port Unreachable cevapları
```

---

## Özet

- Hedefe UDP paketi gönderilir (Nmap varsayılanı **port 40125**).
- **ICMP Port Unreachable** veya UDP cevabı gelirse host ayaktadır.
- TCP'yi filtreleyip UDP'yi gözden kaçıran firewall'lara karşı kullanılır.
- Nmap'te `-PU`, hping3'te `-2`.

---
