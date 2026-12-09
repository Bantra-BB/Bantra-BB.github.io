# TCP Connect Scan

TCP connect scan (full open scan), her hedef portla **3-way handshake'i tamamen kurarak** portun açık olup olmadığını anlayan tekniktir. Tarayıcı paketleri kendisi oluşturmaz, işletim sisteminin standart `connect()` sistem çağrısını kullanır. Yani bir web tarayıcısının ya da `ssh` istemcisinin bağlantı kurmasından farksızdır.

---

## Nasıl çalışır?

**Port açıksa:**
```
Tarayıcı  ---- SYN ------>  Hedef
Tarayıcı  <--- SYN/ACK ---  Hedef
Tarayıcı  ---- ACK ------>  Hedef      (bağlantı kuruldu)
Tarayıcı  ---- RST ------>  Hedef      (bağlantı hemen kapatılır)
```

**Port kapalıysa:**
```
Tarayıcı  ---- SYN ------>  Hedef
Tarayıcı  <--- RST/ACK ---  Hedef
```

| Cevap | Yorum |
|-------|-------|
| SYN/ACK (ve handshake tamamlanır) | Port **açık** |
| RST/ACK | Port **kapalı** |
| Cevap yok / ICMP unreachable | Port **filtreli** |

---

## Uygulama

**Nmap:**
```bash
nmap -sT 10.10.10.10
nmap -sT -p 1-1000 10.10.10.10
```

Root/admin yetkisi olmayan bir kullanıcı Nmap'i çalıştırırsa, varsayılan tarama türü otomatik olarak `-sT` olur.

**Netcat:**
```bash
nc -zv 10.10.10.10 20-100
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/portscan/tcp
msf6 > set RHOSTS 10.10.10.10
msf6 > set PORTS 1-1000
msf6 > run
```

---

## Avantaj ve dezavantajları

| Avantaj | Dezavantaj |
|---------|-----------|
| **Root/admin yetkisi gerekmez** | Handshake tamamlandığı için hedef uygulamanın **loglarına düşer** |
| Sonuçlar güvenilirdir, gerçek bağlantı kurulur | IDS'ler tarafından kolayca tespit edilir |
| Proxy ve proxychains üzerinden çalışabilen tek tarama türüdür | Her port için tam bağlantı kurulduğundan SYN scan'den yavaştır |

> **Kritik nokta:** Raw paket oluşturulamayan durumlarda, yani yetki yoksa veya trafik proxy/Tor üzerinden geçiyorsa, kullanılabilecek tek TCP tarama türü connect scan'dir.

---

## Özet

- 3-way handshake **tamamen** kurulur, ardından RST ile kapatılır.
- SYN/ACK → açık, RST → kapalı, cevap yok → filtreli.
- Yetki gerektirmez ama **en gürültülü** TCP tarama türüdür, loglara düşer.
- Nmap'te `-sT`. Yetkisiz kullanıcıda varsayılan tarama türüdür.
