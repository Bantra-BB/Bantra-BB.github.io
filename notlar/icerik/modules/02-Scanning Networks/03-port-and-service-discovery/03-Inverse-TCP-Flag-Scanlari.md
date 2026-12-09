# Inverse TCP Flag Scanları

Inverse TCP flag scan, hedefe **SYN içermeyen** alışılmadık flag kombinasyonlarıyla paket gönderen tarama ailesidir. "Inverse" denmesinin nedeni mantığın tersine çalışmasıdır: diğer taramalarda **açık port cevap verir**, burada ise **kapalı port cevap verir**, açık port sessiz kalır.

Bu aileye dört tarama girer: **FIN**, **NULL**, **Xmas** ve **Maimon**.

---

## Temel mantık — RFC 793

TCP standardı (RFC 793), SYN, RST veya ACK içermeyen beklenmedik bir paket geldiğinde şunu söyler:

- Port **kapalıysa** → host **RST** göndermelidir.
- Port **açıksa** → paket sessizce **düşürülür**.

| Cevap | Yorum |
|-------|-------|
| Cevap yok | Port **açık veya filtreli** (open\|filtered) |
| RST/ACK | Port **kapalı** |
| ICMP Unreachable (Type 3, Code 1, 2, 3, 9, 10, 13) | Port **filtreli** |

> **Kritik nokta:** **Windows** bu kurala uymaz. Port açık da olsa kapalı da olsa RST gönderir. Bu yüzden inverse flag taramaları Windows hedeflerde bütün portları kapalı gösterir. Aynı davranış Cisco, BSDI, HP/UX, MVS ve IRIX gibi bazı sistemlerde de görülür. Bu taramalar esas olarak **UNIX/Linux** hedeflerde işe yarar.

---

## Tarama türleri

| Tarama | Gönderilen flag'ler | Nmap | hping3 |
|--------|---------------------|------|--------|
| **FIN** | FIN | `-sF` | `-F` |
| **NULL** | Hiçbiri (tüm flag'ler 0) | `-sN` | (flag vermeden) |
| **Xmas** | FIN + PSH + URG | `-sX` | `-F -P -U` |
| **Maimon** | FIN + ACK | `-sM` | `-F -A` |

**Xmas** adı, flag'lerin bir Noel ağacının ışıkları gibi "yanmasından" gelir.

**Maimon** scan, onu keşfeden Uriel Maimon'un adını taşır. RFC'ye göre FIN/ACK paketine açık ya da kapalı her port RST ile cevap vermelidir. Ancak bazı **BSD tabanlı** sistemler açık portta paketi düşürür. Tarama bu sapmadan yararlanır.

---

## Uygulama

**Nmap:**
```bash
sudo nmap -sF 10.10.10.10       # FIN
sudo nmap -sN 10.10.10.10       # NULL
sudo nmap -sX 10.10.10.10       # Xmas
sudo nmap -sM 10.10.10.10       # Maimon
sudo nmap --scanflags URGPSHFIN 10.10.10.10   # istenen flag kombinasyonuyla özel tarama
```

**hping3:**
```bash
hping3 -F -p 80 -c 1 10.10.10.10          # FIN
hping3 -p 80 -c 1 10.10.10.10             # NULL (hping3 varsayılanda flag set etmez)
hping3 -F -P -U -p 80 -c 1 10.10.10.10    # Xmas
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/portscan/xmas
```

---

## Avantaj ve dezavantajları

| Avantaj | Dezavantaj |
|---------|-----------|
| SYN içermediği için yalnızca SYN'leri engelleyen **stateless firewall**'ları atlatabilir | **Windows** ve bazı sistemlerde çalışmaz |
| Bağlantı kurulmadığından uygulama loglarına düşmez | Cevap gelmemesi **belirsizdir**: açık mı, filtreli mi? |
| | Alışılmadık flag kombinasyonları IDS imzalarına kolayca takılır |
| | Raw paket gerektirdiği için root yetkisi ister |

---

## Özet

- SYN içermeyen paketler gönderilir. **Kapalı port RST** verir, **açık port sessiz** kalır.
- **FIN** (`-sF`), **NULL** (`-sN`), **Xmas: FIN+PSH+URG** (`-sX`), **Maimon: FIN+ACK** (`-sM`).
- RFC 793'e dayanır. **Windows'ta çalışmaz**, çünkü Windows her durumda RST döner.
- Sonuç en iyi ihtimalle **open|filtered** olur, kesin "open" sonucu vermez.
