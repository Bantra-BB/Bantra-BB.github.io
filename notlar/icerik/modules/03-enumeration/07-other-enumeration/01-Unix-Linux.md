# Unix/Linux Enumeration

Unix/Linux sistemlerde, geçmişten kalma bazı "r-servisleri" (remote services) ve bilgi servisleri, kimlik doğrulaması zayıf olduğu için enumeration'a açıktır. Bu servisler modern sistemlerde çoğunlukla kapalıdır ama eski sunucularda, gömülü cihazlarda ve yanlış yapılandırılmış ortamlarda hâlâ karşına çıkar. CEH, bunları Unix/Linux enumeration başlığı altında toplar.

Elde edilebilecekler:

- Sistemde **oturum açmış kullanıcılar** ve son giriş bilgileri
- Kullanıcı adları ve ev dizinleri
- Çalışan RPC servisleri ve NFS export'ları
- Servis banner'larından OS/sürüm bilgisi

---

## finger

`finger`, bir kullanıcı hakkında bilgi (tam ad, ev dizini, son oturum, kabukta ne yaptığı) döndüren eski bir servistir. Açıksa kullanıcı varlığını doğrular.

| Port | Protokol | Servis |
|------|----------|--------|
| **79** | TCP | finger |

```bash
finger @10.10.10.10              # oturum açmış kullanıcılar
finger root@10.10.10.10          # belirli kullanıcı
finger admin@10.10.10.10
```

Geçerli kullanıcıda dolu bilgi, geçersizde `no such user` döner — bu fark kullanıcı adlarını doğrular.

---

## rusers, rwho, rexec (r-servisleri)

Berkeley r-servisleri, uzaktan kullanıcı ve oturum bilgisi verir:

| Komut/servis | Ne yapar |
|--------------|----------|
| `rusers` | Ağdaki makinelerde oturum açmış kullanıcıları listeler |
| `rwho` | Ağdaki kullanıcıları ve makineleri gösterir (rwhod servisi) |
| `rexec` / `rlogin` / `rsh` | Uzaktan komut/oturum (kimlik doğrulaması çok zayıf) |

```bash
rusers -l 10.10.10.10            # detaylı kullanıcı listesi
rwho
```

> **Not:** r-servisleri trafiği şifrelemez ve host tabanlı güvene dayanır (`.rhosts`, `hosts.equiv`). Bu yüzden tehlikelidirler ve yerlerini SSH almıştır. Bir sistemde hâlâ açıksalar bu başlı başına bir bulgudur.

---

## rpcinfo ve showmount

RPC ve NFS enumeration (SMB-RPC ve NTP-NFS notlarında detaylı) Unix tarafında da kritiktir:

```bash
rpcinfo -p 10.10.10.10           # kayıtlı RPC servisleri
showmount -e 10.10.10.10         # NFS export'ları
```

---

## Banner grabbing (Telnet, SSH, SMTP)

Açık servislerin banner'ları OS ve sürüm bilgisi sızdırır:

```bash
nc -nv 10.10.10.10 23            # Telnet banner (port 23)
nc -nv 10.10.10.10 22            # SSH sürümü (örn. "SSH-2.0-OpenSSH_8.2p1 Ubuntu")
telnet 10.10.10.10 25            # SMTP banner
nmap -sV -p 22,23,25,79 10.10.10.10   # toplu sürüm tespiti
```

SSH banner'ındaki dağıtım bilgisi (`Ubuntu`, `Debian`) işletim sistemini, sürüm numarası ise olası zafiyetleri işaret eder.

---

## /etc ve sistem bilgisi (erişim varsa)

Bir şekilde (NFS export, zayıf servis, düşük yetkili shell) dosya sistemine erişim sağlandıysa, klasik enumeration dosyaları:

| Dosya | İçeriği |
|-------|---------|
| `/etc/passwd` | Kullanıcı adları, UID, ev dizinleri, kabuklar |
| `/etc/group` | Gruplar ve üyeleri |
| `/etc/*-release` | Dağıtım ve sürüm |
| `/etc/exports` | NFS export tanımları |

> **Not:** `/etc/passwd` artık parola hash'i içermez (onlar `/etc/shadow`'da ve sadece root okur), ama kullanıcı adı ve kabuk bilgisi enumeration için yeterlidir.

---

## Özet

- Unix/Linux'ta eski bilgi ve r-servisleri enumeration'a açıktır: **finger** (79) kullanıcı doğrular, **rusers/rwho** oturumları listeler.
- r-servisleri (rexec/rlogin/rsh) host tabanlı zayıf güvene dayanır; açık olmaları başlı başına bulgudur.
- **rpcinfo** RPC servislerini, **showmount -e** NFS export'larını verir.
- Telnet/SSH/SMTP **banner grabbing** OS ve sürüm bilgisini sızdırır; `nmap -sV` ile toplu alınır.
- Dosya erişimi varsa `/etc/passwd`, `/etc/group`, `/etc/*-release` kullanıcı ve sistem bilgisini verir.

---

Devamı:
- [SMB ve RPC Enumeration](00-SMB-ve-RPC.md)
- [IPsec, VoIP, BGP ve Diğer](02-IPsec-VoIP-BGP-ve-Diger.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
