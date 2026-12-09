# IP Protocol Ping Scan

IP protocol ping scan, belirli bir TCP/UDP portunu değil, **IP başlığındaki protokol numarasını** değiştirerek hosta farklı protokollerde paketler gönderen tekniktir. Firewall'ın hangi protokolü geçirdiği bilinmediğinde, aynı anda birden fazla protokolü deneyerek en az birinden cevap almayı hedefler.

---

## Protokol numarası nedir?

Her IP paketinin başlığında, paketin içinde hangi üst katman protokolünün taşındığını belirten 8 bitlik bir **Protocol** alanı bulunur. Sık karşılaşılan değerler:

| Numara | Protokol |
|--------|----------|
| 1 | ICMP |
| 2 | IGMP |
| 4 | IP-in-IP (IP encapsulation) |
| 6 | TCP |
| 17 | UDP |
| 47 | GRE |
| 50 | ESP (IPsec) |
| 132 | SCTP |

---

## Nasıl çalışır?

Nmap, belirtilen her protokol numarasıyla bir IP paketi gönderir. Varsayılan olarak **ICMP (1), IGMP (2) ve IP-in-IP (4)** paketleri gider. ICMP, TCP, UDP ve SCTP gibi bilinen protokoller için uygun başlık eklenir. Diğerleri ise sadece IP başlığıyla, boş gönderilir.

| Cevap | Yorum |
|-------|-------|
| Aynı protokolde bir cevap | Protokol destekleniyor, **host ayakta** |
| ICMP Protocol Unreachable (Type 3, Code 2) | Protokol desteklenmiyor ama **host ayakta** |
| Cevap yok | Host kapalı veya paket filtrelendi |

> **Kritik nokta:** UDP ping'deki mantığın aynısı burada da geçerlidir. "Protocol Unreachable" hatası bile, hatayı gönderen bir host olduğunu kanıtlar.

---

## Uygulama

**Nmap:**
```bash
nmap -sn -PO 10.10.10.10                 # varsayılan: ICMP, IGMP, IP-in-IP
nmap -sn -PO1,6,17 10.10.10.0/24         # ICMP, TCP, UDP
nmap -sn -PO47,50 10.10.10.10            # GRE ve ESP (VPN cihazları için)
```

**hping3 (raw IP modu):**
```bash
hping3 -0 -H 47 -c 1 10.10.10.10         # protokol numarası 47 (GRE) ile ham IP paketi
```

---

## `-PO` ile `-sO` farkı

İki bayrak birbirine benzediği için karıştırılabilir:

| Bayrak | Ne yapar |
|--------|----------|
| `-PO` | **Host discovery.** Birkaç protokol numarasıyla hostun ayakta olup olmadığını kontrol eder |
| `-sO` | **IP protocol scan.** Hostun hangi IP protokollerini desteklediğini tek tek listeler (port taraması gibi ama protokoller için) |

---

## Özet

- Port yerine IP başlığındaki **protokol numarası** değiştirilerek farklı protokollerde paket gönderilir.
- Varsayılan protokoller: **ICMP (1), IGMP (2), IP-in-IP (4)**.
- Herhangi bir cevap, **ICMP Protocol Unreachable** dahil, hostun ayakta olduğunu gösterir.
- Nmap'te keşif için `-PO`, protokol listesi çıkarmak için `-sO` kullanılır.

---
