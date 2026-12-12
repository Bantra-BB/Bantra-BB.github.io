# NetBIOS Enumeration — Tespit ve Savunma

NetBIOS, Windows ağlarında geriye dönük uyumluluk için hâlâ açık bırakılan eski bir servistir. Çoğu modern ağda NetBIOS'a gerçekten ihtiyaç yoktur; DNS isim çözümlemeyi, 445/TCP üzerindeki SMB de dosya paylaşımını tek başına karşılar. Bu yüzden en etkili savunma, NetBIOS'u gereken yerler dışında **tamamen kapatmak** ve anonim erişimi engellemektir.

---

## Tespit: enumeration'ın izleri

| Teknik | Tipik iz |
|--------|----------|
| `nbtscan`, `nbtstat -A` sweep | Tek kaynaktan çok sayıda hosta kısa sürede **137/UDP** isim sorgusu (NBSTAT query) |
| Null session | `IPC$` paylaşımına **ANONYMOUS LOGON** hesabıyla açılan ağ oturumu |
| Paylaşım listeleme | Çok sayıda makinede kısa sürede `IPC$` erişimi ve `srvsvc` named pipe çağrıları |
| Kullanıcı/grup listeleme | `samr` named pipe üzerinden SAM sorguları |

**Windows olay kayıtları (Security log):**

| Event ID | Anlamı | Neye bakılır |
|----------|--------|--------------|
| **4624** | Başarılı oturum açma | Logon Type **3** (network) + hesap adı **ANONYMOUS LOGON** → null session |
| **4625** | Başarısız oturum açma | Tek kaynaktan çok sayıda başarısız deneme → brute force / spraying |
| **5140** | Ağ paylaşımına erişildi | Share Name `\\*\IPC$`, beklenmeyen kaynak IP'ler |
| **5145** | Paylaşımdaki nesneye erişim kontrolü | `srvsvc`, `samr`, `lsarpc` pipe'larına erişim (Detailed File Share auditing açık olmalı) |

**Wireshark filtreleri:**
```
nbns                                  # tüm NetBIOS Name Service trafiği
nbns.flags.opcode == 0 && nbns.type == 33    # NBSTAT (node status) sorguları — nbtstat -A / nbtscan
smb2.tree contains "IPC$"                    # IPC$ bağlantıları
```

**Snort kuralı örneği (NetBIOS sweep tespiti):**
```
alert udp any any -> $HOME_NET 137 (msg:"Olasi NetBIOS Name Sweep"; detection_filter:track by_src, count 15, seconds 10; sid:1000101; rev:1;)
```

Aynı kaynaktan 10 saniye içinde 15'ten fazla 137/UDP paketi geldiğinde alarm üretir.

---

## Savunma önlemleri

**NetBIOS over TCP/IP'yi kapat:**
- Ağ bağdaştırıcısı → IPv4 özellikleri → Advanced → WINS sekmesi → **Disable NetBIOS over TCP/IP**.
- Toplu uygulama için DHCP seçeneği (Microsoft vendor option) veya registry: her arayüz için `HKLM\SYSTEM\CurrentControlSet\Services\NetBT\Parameters\Interfaces\Tcpip_{GUID}\NetbiosOptions = 2`.
- Bu ayar aynı zamanda **NBT-NS poisoning** (Responder gibi araçlarla isim sorgusunu zehirleyip hash yakalama) saldırısını da önler.

**Portları filtrele:**
- Perimeter firewall'da **135, 137, 138, 139, 445** portlarını dış ağa tamamen kapat.
- İç ağda iş istasyonları arasında SMB/NetBIOS trafiğine gerek yoktur; host firewall ile iş istasyonundan iş istasyonuna 139/445 bağlantılarını engelle. Bu, yanal hareketi de zorlaştırır.

**Anonim erişimi kısıtla (Group Policy → Security Options):**

| Politika | Önerilen değer |
|----------|----------------|
| Network access: Do not allow anonymous enumeration of SAM accounts | Enabled |
| Network access: Do not allow anonymous enumeration of SAM accounts and shares | Enabled |
| Network access: Restrict anonymous access to Named Pipes and Shares | Enabled |
| Network access: Let Everyone permissions apply to anonymous users | Disabled |
| Network access: Allow anonymous SID/Name translation | Disabled |

Bu politikalar registry'de `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` altındaki `RestrictAnonymous`, `RestrictAnonymousSAM` ve `EveryoneIncludesAnonymous` değerlerine karşılık gelir.

**Paylaşımları sıkılaştır:**
- Gereksiz **File and Printer Sharing** servisini kapat; paylaşım yapmayan makinede `<20>` kaydı oluşmaz.
- Paylaşım izinlerinde `Everyone` yerine yalnızca ihtiyacı olan grupları yetkilendir (least privilege).
- **SMBv1**'i kapat; hem eski anonim davranışları hem de bilinen kritik zafiyetleri taşır.

**Denetimi aç:**
- **Audit Logon**, **Audit File Share** ve **Audit Detailed File Share** alt kategorilerini etkinleştir ve 4624/5140/5145 olaylarını SIEM'e aktar.
- ANONYMOUS LOGON + Logon Type 3 olaylarına korelasyon kuralı yaz.

> **Dikkat:** NetBIOS'u kapatmadan önce ağda ona bağımlı eski uygulama, yazıcı veya eski Windows sürümü olup olmadığını kontrol et. Kapatma işlemini önce pilot bir grupta dene.

---

## Özet

- Enumeration izleri: tek kaynaktan **137/UDP** sweep, **ANONYMOUS LOGON** ile Logon Type 3 (Event **4624**), `IPC$` erişimi (Event **5140**).
- En etkili önlem: **NetBIOS over TCP/IP'yi kapatmak** ve 135-139, 445 portlarını filtrelemek.
- GPO ile anonim SAM/paylaşım enumeration'ını ve anonim SID/isim çevirisini kapat.
- Gereksiz paylaşımları kaldır, izinleri daralt, SMBv1'i kapat, paylaşım erişimini denetle.

---

Devamı:
- [NetBIOS Enumeration Nedir](00-Nedir.md)
- [nbtstat ve net Komutları](01-nbtstat-ve-net-Komutlari.md)
- [NetBIOS Enumeration Araçları](02-NetBIOS-Enumeration-Araclari.md)
