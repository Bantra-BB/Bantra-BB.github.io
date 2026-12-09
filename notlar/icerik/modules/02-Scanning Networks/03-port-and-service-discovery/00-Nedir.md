# Port ve Servis Keşfi Nedir

Host discovery ile canlı hostlar bulunduktan sonra sıradaki soru şudur: **bu hostlarda hangi kapılar açık ve arkalarında ne çalışıyor?** Port ve servis keşfi, hedef hostlardaki açık TCP/UDP portlarını, bu portlarda çalışan servisleri ve sürümlerini ortaya çıkarma adımıdır. Saldırı yüzeyi doğrudan bu adımın çıktısıdır: açık olmayan bir porttaki servise saldırılamaz.

---

## Port nedir?

Port, bir host üzerinde çalışan farklı servisleri birbirinden ayıran 16 bitlik bir numaradır. Bu yüzden **0 ile 65535** arasında, TCP ve UDP için ayrı ayrı 65536 port vardır. IP adresi hostu, port numarası ise o host üzerindeki servisi gösterir.

| Aralık | İsim | Açıklama |
|--------|------|----------|
| 0 – 1023 | Well-known ports | Standart servisler (HTTP, SSH, DNS…). Dinlemek için genelde yönetici yetkisi gerekir |
| 1024 – 49151 | Registered ports | IANA'ya kayıtlı uygulama portları (MySQL 3306, RDP 3389…) |
| 49152 – 65535 | Dynamic / private ports | İstemci tarafında geçici (ephemeral) bağlantılar için kullanılır |

---

## Sık karşılaşılan portlar

| Port | Protokol | Servis |
|------|----------|--------|
| 20/21 | TCP | FTP (veri/kontrol) |
| 22 | TCP | SSH |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 88 | TCP/UDP | Kerberos |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 135 | TCP | Microsoft RPC |
| 137-139 | TCP/UDP | NetBIOS |
| 143 | TCP | IMAP |
| 161/162 | UDP | SNMP |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB |
| 1433 | TCP | Microsoft SQL Server |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 5432 | TCP | PostgreSQL |
| 5900 | TCP | VNC |

---

## Nmap port durumları

Nmap bir portu tarar ve sonucu altı durumdan biriyle raporlar:

| Durum | Anlamı |
|-------|--------|
| **open** | Portta bağlantı kabul eden bir servis var |
| **closed** | Port erişilebilir ama dinleyen servis yok (RST döner) |
| **filtered** | Paket bir firewall tarafından engellendiği için durum belirlenemiyor |
| **unfiltered** | Port erişilebilir ama açık mı kapalı mı belirlenemiyor (sadece ACK scan'de) |
| **open\|filtered** | Cevap gelmedi. Port açık da olabilir, filtreli de (UDP, FIN, NULL, Xmas scan'lerde) |
| **closed\|filtered** | Kapalı mı filtreli mi ayırt edilemiyor (sadece IDLE scan'de) |

---

## Tarama teknikleri — genel bakış

| Teknik | Nmap | Yetki | Gizlilik | Not |
|--------|------|-------|----------|-----|
| TCP Connect | `-sT` | Gerekmez | Düşük | Handshake tamamlanır, loglara düşer |
| Stealth SYN (half-open) | `-sS` | Root | Orta | Varsayılan tarama türü |
| FIN / NULL / Xmas | `-sF` `-sN` `-sX` | Root | Yüksek | Windows'ta çalışmaz |
| Maimon | `-sM` | Root | Yüksek | FIN/ACK gönderir |
| ACK Flag Probe | `-sA` | Root | Orta | Açık/kapalı değil, filtreli/filtresiz ayırır |
| IDLE / IPID | `-sI` | Root | Çok yüksek | Zombie host üzerinden, kendi IP'n görünmez |
| UDP | `-sU` | Root | Orta | Yavaş ve belirsiz |
| SCTP INIT / COOKIE ECHO | `-sY` `-sZ` | Root | Orta / Yüksek | Telekom ortamları |
| List Scan | `-sL` | Gerekmez | Tam | Hedefe paket göndermez |

---

## Port seçimi

```bash
nmap -p 22 10.10.10.10               # tek port
nmap -p 22,80,443 10.10.10.10        # liste
nmap -p 1-1000 10.10.10.10           # aralık
nmap -p- 10.10.10.10                 # tüm portlar (1-65535)
nmap -F 10.10.10.10                  # en yaygın 100 port
nmap --top-ports 500 10.10.10.10     # en yaygın 500 port
nmap -p U:53,161,T:22,80 -sS -sU 10.10.10.10   # TCP ve UDP portlarını birlikte belirt
```

Herhangi bir port belirtilmezse Nmap en yaygın **1000** portu tarar.

---

## Özet

- Port numaraları 0-65535 arasındadır: **well-known** (0-1023), **registered** (1024-49151), **dynamic** (49152-65535).
- Nmap port durumları: **open, closed, filtered, unfiltered, open|filtered, closed|filtered**.
- Tarama tekniği seçimi; yetkiye, hedef işletim sistemine, firewall türüne ve gizlilik ihtiyacına göre yapılır.
- Varsayılan olarak en yaygın 1000 port taranır. `-p-` tüm portları tarar.
