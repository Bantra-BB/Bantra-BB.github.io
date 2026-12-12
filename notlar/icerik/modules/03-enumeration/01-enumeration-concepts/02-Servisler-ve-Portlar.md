# Enumeration için Servisler ve Portlar

Enumeration'ın girdisi, scanning aşamasında bulunan açık portlardır. Hangi portun hangi servise ait olduğunu ve o servisten ne tür bilgi çıkarılabileceğini bilmek, hangi enumeration tekniğinin uygulanacağını belirler. CEH sınavında bu tablo doğrudan soru olarak gelir ("X portu hangi servise aittir", "zone transfer hangi portu kullanır" gibi), bu yüzden ezberlenmesi gereken notlardan biridir.

---

## Port tablosu

| Port | Protokol | Servis | Enumeration ile ne çıkar? |
|------|----------|--------|---------------------------|
| **20/21** | TCP | FTP | Anonymous login, dosya listesi, banner |
| **22** | TCP | SSH | Banner, sürüm, desteklenen algoritmalar |
| **25** | TCP | SMTP | `VRFY`/`EXPN`/`RCPT TO` ile geçerli kullanıcılar |
| **53** | TCP/UDP | DNS | Zone transfer (TCP), hostname ve iç IP'ler |
| **69** | UDP | TFTP | Kimlik doğrulamasız dosya çekme (config dosyaları) |
| **123** | UDP | NTP | Bağlı hostlar, sunucu bilgisi, zaman kaynağı |
| **135** | TCP/UDP | Microsoft RPC Endpoint Mapper | Kayıtlı RPC servisleri ve dinledikleri portlar |
| **137** | UDP | NetBIOS Name Service (NBNS) | NetBIOS adları, domain/workgroup, çalışan servisler |
| **138** | UDP | NetBIOS Datagram Service | Bağlantısız NetBIOS iletişimi, browser duyuruları |
| **139** | TCP | NetBIOS Session Service (SMB over NetBIOS) | Paylaşımlar, kullanıcılar, null session |
| **161** | UDP | SNMP | Cihaz bilgisi, kullanıcılar, süreçler, yazılımlar, routing |
| **162** | TCP/UDP | SNMP Trap | Agent'tan manager'a giden uyarılar |
| **179** | TCP | BGP | Komşu router'lar, AS bilgisi, route'lar |
| **389** | TCP/UDP | LDAP | AD kullanıcıları, gruplar, OU yapısı, bilgisayarlar |
| **445** | TCP/UDP | SMB over TCP (Direct Host) | Paylaşımlar, kullanıcılar, OS bilgisi, politikalar |
| **500** | UDP | ISAKMP / IKE | VPN gateway tespiti, şifreleme parametreleri |
| **2049** | TCP/UDP | NFS | Export edilen dizinler ve erişim izinleri |
| **3268** | TCP | Global Catalog | Forest genelindeki AD nesneleri |
| **5060/5061** | TCP/UDP | SIP (5061: TLS) | VoIP cihazları, dahili numaralar (extension) |

---

## Ezber için gruplama

Tabloyu tek tek ezberlemek yerine servis ailelerine ayırmak işi kolaylaştırır:

**Windows ağ servisleri:** `135` RPC → `137` isim → `138` datagram → `139` oturum → `445` SMB. NetBIOS üçlüsü 137-138-139'dur; 137 ve 138 UDP, 139 TCP'dir. 445, SMB'nin NetBIOS'a ihtiyaç duymadan doğrudan TCP üzerinde çalışan halidir.

**Yönetim servisleri:** `161` SNMP sorgu (agent dinler), `162` SNMP trap (manager dinler). `123` NTP.

**Dizin servisleri:** `389` LDAP, `636` LDAPS (LDAP over SSL), `3268` Global Catalog, `3269` Global Catalog over SSL.

**İsim servisi:** `53` DNS. Normal sorgular UDP 53 üzerinden gider; **zone transfer TCP 53** kullanır, çünkü aktarılan veri büyüktür.

**Diğer:** `25` SMTP, `500` IKE, `2049` NFS, `5060` SIP, `179` BGP, `69` TFTP.

> **Sınav notu:** "SMB over NetBIOS" = **139/TCP**, "SMB over TCP / Direct Host" = **445/TCP**. "NetBIOS Name Service" = **137/UDP**. Bu üçü sık karıştırılır.

---

## Bu portları tek seferde taramak

Lab'da hedefte enumeration'a uygun servisleri hızlıca görmek için:

```bash
sudo nmap -sS -sU -sV -p T:21,22,25,53,135,139,179,389,445,2049,3268,5060,U:53,69,123,137,138,161,162,500,5060 10.10.10.10
```

`-sS` ile TCP, `-sU` ile UDP taraması birlikte yapılır; `T:` ve `U:` önekleri hangi portun hangi protokolle taranacağını belirtir. UDP taraması yavaş olduğu için portları bu şekilde sınırlamak süreyi çok kısaltır.

---

## Özet

- Enumeration'a hangi servisle başlanacağını scanning'den gelen açık port listesi belirler.
- NetBIOS: **137/UDP** isim, **138/UDP** datagram, **139/TCP** oturum. SMB direct host: **445/TCP**.
- SNMP: **161/UDP** sorgu, **162** trap. LDAP: **389**, Global Catalog: **3268**.
- DNS sorguları UDP 53, **zone transfer TCP 53**.

---

Devamı:
- [Enumeration Nedir](00-Nedir.md)
- [Enumeration Teknikleri](01-Enumeration-Teknikleri.md)
