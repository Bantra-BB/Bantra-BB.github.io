# Diğer Enumeration Teknikleri — Tespit ve Savunma

Bu nottaki servislerin ortak noktası, çoğunun ya eski (r-servisleri, finger, TFTP) ya da özel amaçlı (IPsec, VoIP, BGP) olmasıdır. Savunma yaklaşımı da ortaktır: **gereksiz olanı kapat**, kalan servisi **kimlik doğrulama ve şifreleme** ile sıkılaştır, erişimi **yetkili host'larla sınırla**.

---

## SMB / RPC

**Tespit:** tek kaynaktan 445/135'e yoğun bağlantı, null session (`ANONYMOUS LOGON`, Event 4624 Type 3), `samr`/`srvsvc` pipe çağrıları, RID cycling (çok sayıda ardışık SID/isim çevirisi).

**Savunma:**
- **SMBv1'i kapat** (eski ve zafiyetli); yalnızca SMBv2/v3 kullan.
- **SMB signing**'i zorunlu kıl; relay saldırılarını zorlaştırır.
- Null session ve anonim enumeration'ı GPO ile kapat (`RestrictAnonymous`, `RestrictAnonymousSAM` — NetBIOS savunma notuna bak).
- 135, 139, 445'i dış ağa kapat; iç ağda iş istasyonları arası SMB'yi host firewall ile kısıtla.
- Paylaşım izinlerinde least privilege uygula.

---

## Unix/Linux (finger, r-servisleri)

**Tespit:** 79'a gelen `finger` sorguları; 512-514'e (rexec/rlogin/rsh) bağlantılar; tek kaynaktan çok sayıda kullanıcı adı denemesi.

**Savunma:**
- **finger servisini kaldır/kapat** (`fingerd`). Modern sistemlerde zaten kurulu değildir.
- **r-servislerini tamamen kaldır**, yerine yalnızca **SSH** kullan. `.rhosts` ve `/etc/hosts.equiv` dosyalarını temizle.
- SSH banner'ından sürüm bilgisini azalt (`DebianBanner no`, özel banner).
- Gereksiz servisleri kapat (en az yüzey ilkesi); `/etc/passwd` okunabilir kalsa da tek başına parola vermez, ama erişimi sınırlı tut.

---

## IPsec (IKE)

**Tespit:** 500/UDP'ye gelen `ike-scan` tipi çok sayıda ISAKMP paketi, özellikle aggressive mode handshake denemeleri.

**Savunma:**
- **Aggressive mode'u kapat**, yalnızca **main mode** kullan.
- Pre-shared key yerine mümkünse sertifika tabanlı kimlik doğrulama.
- VPN gateway'e erişimi gerekli IP aralıklarıyla sınırla; IKE'yi herkese açma.

---

## VoIP (SIP)

**Tespit:** 5060'a gelen çok sayıda `OPTIONS`/`REGISTER`/`INVITE` isteği (svmap/svwar deseni), ardışık extension denemeleri.

**Savunma:**
- SIP sunucusunu kimlik doğrulamalı yapılandır; anonim REGISTER'ı kapat.
- Extension brute force'a karşı rate limiting ve fail2ban benzeri engelleme.
- SIP'i yalnızca güvenilir ağlardan eriş; internete açıksa **SIP over TLS (5061)** + SBC (Session Border Controller) kullan.
- User-Agent banner'ını sadeleştir.

---

## BGP

**Savunma:** BGP komşularını yalnızca tanımlı peer'larla kur, **TCP-MD5/TCP-AO** ile oturumu kimlik doğrula, prefix filtreleme ve RPKI uygula; 179'u yalnızca peer router'lara aç.

---

## FTP / TFTP

**Tespit:** 21'e anonim giriş denemeleri; 69/UDP'ye tahmin edilen dosya adlarıyla `RRQ` (read request) paketleri.

**Savunma:**
- FTP'de **anonim girişi kapat**; mümkünse düz FTP yerine **SFTP/FTPS** kullan (FTP kimlik bilgisini düz metin taşır).
- **TFTP'yi kapat**; gerçekten gerekliyse yalnızca yönetim VLAN'ında, erişimi sıkı firewall kurallarıyla sınırla. TFTP kimlik doğrulaması olmadığı için internete asla açma.

---

## IPv6

**Savunma:** Kullanılmayan IPv6'yı cihazlarda kapat; kullanılıyorsa IPv6 için de firewall kurallarını IPv4 kadar sıkı yaz (çoğu sızıntı "IPv4 korunmuş ama IPv6 unutulmuş" durumundan çıkar). RA Guard, DHCPv6 Guard gibi L2 korumalarını etkinleştir.

---

## Özet

- Ortak ilke: **gereksiz servisi kapat**, kalanı **kimlik doğrulama + şifreleme** ile sıkılaştır, erişimi **yetkili host'lara** daralt.
- SMBv1 kapat + signing zorunlu; finger ve r-servislerini kaldırıp SSH'a geç.
- IPsec'te aggressive mode kapat; VoIP'te anonim REGISTER kapat + rate limit; TFTP'yi kapat, FTP'de anonim girişi kaldır.
- IPv6 kurallarını IPv4 kadar sıkı yaz — unutulan IPv6 sık bir sızıntı kaynağıdır.

---

Devamı:
- [SMB ve RPC Enumeration](00-SMB-ve-RPC.md)
- [Unix/Linux Enumeration](01-Unix-Linux.md)
- [IPsec, VoIP, BGP ve Diğer](02-IPsec-VoIP-BGP-ve-Diger.md)
