# IPsec, VoIP, BGP ve Diğer Enumeration

CEH, protokol bazlı enumeration'ı tamamlamak için birkaç ek servisi daha "diğer teknikler" başlığında toplar. Bunlar daha az sıklıkla karşına çıkar ama sınavda port ve araç eşlemeleriyle sorulabilir. Bu not, IPsec, VoIP, BGP, FTP/TFTP ve IPv6 enumeration'ını özetler.

---

## IPsec enumeration

IPsec VPN'ler, güvenli tünel kurmadan önce **IKE (Internet Key Exchange)** ile anahtar değişimi yapar. IKE'nin cevapları, bir VPN gateway'in varlığını ve desteklediği şifreleme/kimlik doğrulama parametrelerini ele verir.

| Port | Protokol | Servis |
|------|----------|--------|
| **500** | UDP | ISAKMP / IKE |
| **4500** | UDP | IKE NAT-T (NAT arkasında) |

```bash
ike-scan 10.10.10.10                 # VPN gateway tespiti + transform setleri
ike-scan -M 10.10.10.10              # çok satırlı okunur çıktı
ike-scan -A 10.10.10.10              # aggressive mode denemesi
```

> **Kritik nokta:** IKE **aggressive mode** açıksa, gateway kimlik doğrulama sürecinde bilgi (hash) sızdırabilir; bu çevrimdışı kırmaya açıktır. Enumeration'da aggressive mode desteğinin tespiti önemli bir bulgudur. Savunma: aggressive mode'u kapatıp main mode kullanmak.

---

## VoIP enumeration

VoIP sistemleri **SIP (Session Initiation Protocol)** ile çağrı kurar. SIP sunucuları sorgulandığında VoIP cihazlarını ve dahili numaraları (extension) sızdırabilir.

| Port | Protokol | Servis |
|------|----------|--------|
| **5060** | TCP/UDP | SIP |
| **5061** | TCP | SIP over TLS |

**SIPVicious** araç seti en bilinenidir:

```bash
svmap 10.10.10.0/24                  # ağdaki SIP cihazlarını bul
svwar -e 100-999 10.10.10.10         # extension (dahili numara) enumeration
svcrack ...                          # extension parolası denemesi
```

Elde edilen: SIP cihazları, User-Agent (cihaz modeli/yazılımı) ve geçerli extension'lar. Extension'lar, VoIP sistemine yönelik sonraki saldırıların (toll fraud, eavesdropping) girdisidir.

---

## BGP enumeration

BGP (Border Gateway Protocol), internet üzerindeki otonom sistemler (AS) arasında yönlendirme bilgisi taşır. Daha çok ISP ve büyük ağ ortamlarında karşına çıkar.

| Port | Protokol | Servis |
|------|----------|--------|
| **179** | TCP | BGP |

Enumeration ile komşu router'lar, **AS numaraları** ve duyurulan route prefix'leri öğrenilebilir. Çoğunlukla yanlış yapılandırılmış veya korumasız router'larda ve pasif olarak bgp.he.net gibi açık route görüntüleyicilerinde incelenir.

---

## FTP ve TFTP enumeration

**FTP (21/TCP):**

```bash
ftp 10.10.10.10                      # anonymous/anonymous dene
nmap -p 21 --script ftp-anon,ftp-syst 10.10.10.10
```

Anonim giriş açıksa dosya listesi ve bazen hassas dosyalar okunur; banner FTP sunucusu sürümünü verir.

**TFTP (69/UDP):** Kimlik doğrulaması **yoktur**. Dosya adı tahmin edilebilirse (örn. router config `running-config`), kimlik doğrulamadan çekilebilir:

```bash
tftp 10.10.10.10
  > get running-config
```

TFTP çoğunlukla ağ cihazı yedeklerinde kullanılır; açık bir TFTP sunucusu cihaz yapılandırmalarını sızdırabilir.

---

## IPv6 enumeration

IPv6 adres uzayı çok büyük olduğu için klasik subnet taraması işe yaramaz; bunun yerine IPv6 hostları keşfetmek için özel araçlar kullanılır:

| Araç | Özelliği |
|------|----------|
| **Enyx** | SNMP üzerinden hedefin IPv6 adresini çeker |
| **IPv6 toolkit (THC)** | `alive6`, `dnsdict6` gibi IPv6 keşif araçları |
| **Nmap** | `-6` bayrağıyla IPv6 taraması |

```bash
nmap -6 -sV fe80::1
alive6 eth0                          # yerel ağda canlı IPv6 hostları
```

---

## Özet

| Teknik | Port | Ana araç | Ana bulgu |
|--------|------|----------|-----------|
| IPsec | 500/UDP | `ike-scan` | VPN gateway, transform setleri, aggressive mode |
| VoIP | 5060 | SIPVicious (`svmap`/`svwar`) | SIP cihazları, extension'lar |
| BGP | 179/TCP | — | AS numaraları, route'lar, komşular |
| FTP | 21 | `ftp`, Nmap `ftp-anon` | anonim giriş, banner |
| TFTP | 69/UDP | `tftp` | kimliksiz config çekme |
| IPv6 | — | Enyx, THC toolkit, `nmap -6` | IPv6 hostları |

- IPsec'te **aggressive mode** tespiti, VoIP'te **extension** listesi en kritik bulgulardır.
- TFTP kimlik doğrulaması olmadığı için açık bir TFTP sunucusu doğrudan risktir.
- IPv6'da adres uzayı büyük olduğundan klasik tarama yerine özel keşif araçları gerekir.

---

Devamı:
- [SMB ve RPC Enumeration](00-SMB-ve-RPC.md)
- [Unix/Linux Enumeration](01-Unix-Linux.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
