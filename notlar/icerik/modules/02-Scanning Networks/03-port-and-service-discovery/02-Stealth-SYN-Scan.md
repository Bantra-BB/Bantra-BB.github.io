# Stealth SYN Scan (Half-Open Scan)

Stealth SYN scan, 3-way handshake'i **yarıda keserek** portun durumunu anlayan tekniktir. SYN gönderilir, cevaba bakılır ve bağlantı kurulmadan RST ile kesilir. Bağlantı hiçbir zaman tamamlanmadığı için buna **half-open scan** da denir. Nmap'in root yetkisiyle çalıştırıldığında kullandığı varsayılan tarama türüdür.

---

## Nasıl çalışır?

**Port açıksa:**
```
Tarayıcı  ---- SYN ------>  Hedef
Tarayıcı  <--- SYN/ACK ---  Hedef
Tarayıcı  ---- RST ------>  Hedef      (ACK yerine RST: bağlantı kurulmaz)
```

**Port kapalıysa:**
```
Tarayıcı  ---- SYN ------>  Hedef
Tarayıcı  <--- RST/ACK ---  Hedef
```

| Cevap | Yorum |
|-------|-------|
| SYN/ACK | Port **açık** |
| RST/ACK | Port **kapalı** |
| Cevap yok (tekrar denemeden sonra) | Port **filtreli** |
| ICMP Unreachable (Type 3, Code 1, 2, 3, 9, 10, 13) | Port **filtreli** |

---

## Neden "stealth"?

Bağlantı tamamlanmadığı için hedef **uygulama** (web sunucusu, SSH servisi vb.) bağlantıyı hiç görmez ve uygulama loglarına kayıt düşmez. Bağlantı yalnızca işletim sisteminin TCP yığınında yarım kalır.

Ancak bu "gizlilik" bugün sınırlıdır. Modern firewall'lar, IDS/IPS'ler ve SIEM kuralları yarım kalan SYN'leri kolayca tespit eder. Stealth ifadesi, connect scan'e göre **daha az iz bıraktığını** anlatır, görünmez olduğunu değil.

---

## Uygulama

**Nmap:**
```bash
sudo nmap -sS 10.10.10.10
sudo nmap -sS -p- -T4 10.10.10.10
```

**hping3:**
```bash
hping3 -S -p 80 -c 1 10.10.10.10          # tek porta SYN: flags=SA → açık, flags=RA → kapalı
hping3 -8 1-1024 -S 10.10.10.10           # scan modu ile port aralığı
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/portscan/syn
msf6 > set RHOSTS 10.10.10.10
msf6 > run
```

---

## Connect scan ile karşılaştırma

| | TCP Connect (`-sT`) | Stealth SYN (`-sS`) |
|---|---|---|
| Handshake | Tamamlanır | Yarıda kesilir |
| Yetki | Gerekmez | Root/admin (raw socket) |
| Uygulama logu | Düşer | Düşmez |
| Hız | Daha yavaş | Daha hızlı |
| Proxy üzerinden | Çalışır | Çalışmaz |

---

## Özet

- SYN gönderilir, SYN/ACK gelirse **RST** ile bağlantı kesilir. Handshake hiç tamamlanmaz.
- SYN/ACK → açık, RST → kapalı, cevap yok / ICMP unreachable → filtreli.
- Uygulama loglarına düşmez ama modern IDS'ler tarafından tespit edilir.
- Nmap'te `-sS`. Root yetkisiyle varsayılan tarama türüdür.
