# SCTP Scanları

SCTP (Stream Control Transmission Protocol), TCP ve UDP'nin özelliklerini birleştiren, mesaj odaklı ve güvenilir bir taşıma katmanı protokolüdür. Özellikle **telekom altyapılarında** (SS7/SIGTRAN, 4G/5G çekirdek ağları, VoIP sinyalleşmesi) kullanılır. SCTP servisleri sıradan TCP/UDP taramasında görünmediği için ayrı tarama teknikleri gerekir.

---

## SCTP'nin 4-way handshake'i

TCP'nin 3 adımlı el sıkışmasından farklı olarak SCTP, bağlantıyı (association) **4 adımda** kurar:

```
İstemci  ---- INIT ---------->  Sunucu
İstemci  <--- INIT-ACK -------  Sunucu    (state cookie içerir)
İstemci  ---- COOKIE-ECHO --->  Sunucu    (cookie'yi geri gönderir)
İstemci  <--- COOKIE-ACK -----  Sunucu    (association kuruldu)
```

Sunucu, INIT-ACK aşamasında kaynak ayırmaz ve durumu bir **cookie** içinde istemciye gönderir. Bu tasarım, TCP'deki SYN flood saldırısına karşı SCTP'yi dayanıklı kılar.

TCP'deki RST'nin SCTP'deki karşılığı **ABORT** paketidir.

---

## SCTP INIT Scan

TCP'deki SYN scan'in SCTP karşılığıdır. Hedefe **INIT** gönderilir, association hiçbir zaman tamamlanmaz.

| Cevap | Yorum |
|-------|-------|
| INIT-ACK | Port **açık** |
| ABORT | Port **kapalı** |
| Cevap yok / ICMP Unreachable | Port **filtreli** |

```bash
sudo nmap -sY 10.10.10.10
sudo nmap -sY -p 2905,3868,36412 10.10.10.10     # M3UA, Diameter, S1AP
```

---

## SCTP COOKIE ECHO Scan

Hedefe, ortada bir INIT-ACK olmadan doğrudan **COOKIE-ECHO** gönderilir. Mantık, TCP'deki inverse flag taramalarına benzer: açık port beklenmedik COOKIE-ECHO'yu sessizce düşürür, kapalı port ABORT döner.

| Cevap | Yorum |
|-------|-------|
| Cevap yok | Port **açık veya filtreli** (open\|filtered) |
| ABORT | Port **kapalı** |

```bash
sudo nmap -sZ 10.10.10.10
```

---

## İki tarama arasındaki fark

| | INIT Scan (`-sY`) | COOKIE ECHO Scan (`-sZ`) |
|---|---|---|
| Gönderilen | INIT | COOKIE-ECHO |
| Açık port | INIT-ACK döner | Sessiz kalır |
| Sonuç netliği | Açık/kapalı/filtreli ayrımı nettir | Açık ile filtreliyi ayıramaz |
| Gizlilik | Daha az gizli | Daha gizli, stateless firewall'ları atlatabilir |

---

## Özet

- SCTP, telekom altyapılarında kullanılan, **4 adımlı handshake**'e sahip bir taşıma protokolüdür. RST'nin karşılığı **ABORT**'tur.
- **INIT scan** (`-sY`): INIT-ACK → açık, ABORT → kapalı. SYN scan'in SCTP karşılığıdır.
- **COOKIE ECHO scan** (`-sZ`): cevap yok → open|filtered, ABORT → kapalı. Daha gizli ama daha belirsizdir.
