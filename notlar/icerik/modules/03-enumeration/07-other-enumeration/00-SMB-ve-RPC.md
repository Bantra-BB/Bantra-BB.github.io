# SMB ve RPC Enumeration

SMB (Server Message Block), Windows ağlarında dosya/yazıcı paylaşımı ve süreçler arası iletişim için kullanılan temel protokoldür. NetBIOS notunda SMB'nin temeline (null session, `net view`) değinildi; bu not, SMB ve onun altyapısı olan RPC'yi Linux araçlarıyla derinlemesine enumerate etmeye odaklanır. CEH bunu "RPC, SMB, and FTP Enumeration" başlığı altında işler.

Elde edilebilecekler:

- Paylaşımlar ve erişim izinleri
- Kullanıcı listesi (RID cycling ile)
- Grup üyelikleri
- Parola politikası ve domain bilgisi
- OS sürümü ve SMB sürümü (SMBv1 hâlâ açık mı?)

---

## Portlar

| Port | Protokol | Servis |
|------|----------|--------|
| **135** | TCP | MS RPC Endpoint Mapper |
| **139** | TCP | SMB over NetBIOS |
| **445** | TCP | SMB over TCP (Direct Host) |

RPC endpoint mapper (135), hangi RPC servisinin hangi dinamik portta çalıştığını eşler. SMB enumeration'da asıl hedef **445**'tir.

---

## SMB enumeration araçları

**enum4linux / enum4linux-ng** — Linux'tan SMB/RPC enumeration'ın İsviçre çakısı. Tek komutla kullanıcıları, grupları, paylaşımları, parola politikasını ve OS bilgisini çeker:

```bash
enum4linux -a 10.10.10.10                   # hepsi (all)
enum4linux -U 10.10.10.10                   # sadece kullanıcılar
enum4linux -S 10.10.10.10                   # sadece paylaşımlar
enum4linux-ng -A 10.10.10.10                # yeni sürüm, JSON/YAML çıktı
```

**smbclient** — paylaşımları listele ve bağlan:

```bash
smbclient -L //10.10.10.10 -N              # paylaşımları listele (null session)
smbclient //10.10.10.10/Paylasim -N        # paylaşıma bağlan
```

`-N` parolasız (null) bağlanmayı dener, `-L` paylaşımları listeler.

**smbmap** — paylaşım erişim izinlerini (READ/WRITE) gösterir:

```bash
smbmap -H 10.10.10.10                       # null session ile izinler
smbmap -H 10.10.10.10 -u user -p 'Parola'   # kimlikli
smbmap -H 10.10.10.10 -u user -p 'Parola' -R Paylasim   # recursive dosya listesi
```

**NetExec (eski CrackMapExec)** — toplu SMB enumeration ve doğrulama:

```bash
nxc smb 10.10.10.10 -u '' -p '' --shares           # null session paylaşımlar
nxc smb 10.10.10.10 -u user -p 'Parola' --users    # kullanıcılar
nxc smb 10.10.10.10 -u user -p 'Parola' --pass-pol # parola politikası
nxc smb 10.10.10.0/24 -u user -p 'Parola'          # subnet geneli doğrulama
```

**Nmap NSE:**

```bash
nmap -p 445 --script smb-os-discovery 10.10.10.10         # OS ve SMB sürümü
nmap -p 445 --script smb-enum-shares,smb-enum-users 10.10.10.10
nmap -p 445 --script smb-protocols 10.10.10.10            # SMBv1 açık mı?
nmap -p 445 --script smb-security-mode 10.10.10.10        # imzalama zorunlu mu?
```

---

## RPC enumeration

**rpcclient** — MS-RPC üzerinden doğrudan sorgu (null session veya kimlikli):

```bash
rpcclient -U "" -N 10.10.10.10              # null session bağlan
```

Bağlandıktan sonra kullanılan komutlar:

| Komut | Ne yapar |
|-------|----------|
| `srvinfo` | Sunucu bilgisi ve OS sürümü |
| `enumdomusers` | Domain kullanıcıları (ad + RID) |
| `enumdomgroups` | Domain grupları |
| `querydominfo` | Domain bilgisi ve politika |
| `getdompwinfo` | Parola politikası |
| `lookupnames administrator` | İsimden SID/RID çözümleme |
| `queryuser 0x1f4` | Belirli bir RID'in kullanıcı detayı |

**rpcinfo** — Linux/Unix RPC servisleri (portmapper üzerinden):

```bash
rpcinfo -p 10.10.10.10                      # kayıtlı RPC servisleri ve portları
```

---

## RID cycling

Windows'ta her kullanıcı/grup bir SID'e sahiptir ve SID'in son parçası **RID**'dir. Yerleşik hesapların RID'leri sabittir (Administrator = 500, Guest = 501, normal kullanıcılar 1000'den başlar). Anonim erişim kısmen açıksa, RID'leri sırayla deneyip (cycling) karşılık gelen kullanıcı adlarını çıkarmak mümkündür:

```bash
enum4linux -r 10.10.10.10                   # RID cycling
nxc smb 10.10.10.10 -u '' -p '' --rid-brute
```

Bu teknik, doğrudan kullanıcı listesi alınamadığında bile isimleri ortaya çıkarabilir.

---

## Özet

- SMB **445** (ve 139) üzerinde çalışır; RPC endpoint mapper **135**'tedir.
- **enum4linux(-ng)** tek komutla kullanıcı/grup/paylaşım/politika çeker; **smbclient** paylaşımları listeler, **smbmap** izinleri gösterir, **NetExec** toplu doğrular.
- **rpcclient** ile null session açıp `enumdomusers`, `querydominfo`, `getdompwinfo` çalıştırılır.
- **RID cycling** (Administrator=500, kullanıcılar 1000+), kullanıcı listesi alınamasa bile isimleri çıkarır.
- Nmap `smb-os-discovery`, `smb-protocols` (SMBv1 kontrolü), `smb-security-mode` (imzalama).

---

Devamı:
- [Unix/Linux Enumeration](01-Unix-Linux.md)
- [IPsec, VoIP, BGP ve Diğer](02-IPsec-VoIP-BGP-ve-Diger.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
