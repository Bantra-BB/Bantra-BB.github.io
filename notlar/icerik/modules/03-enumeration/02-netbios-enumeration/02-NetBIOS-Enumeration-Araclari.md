# NetBIOS Enumeration Araçları

`nbtstat` tek bir makineyi sorgular. Bir subnet'in tamamını taramak, sonuçları tablo halinde görmek veya kullanıcı hesaplarını uzaktan listelemek için ek araçlar kullanılır. Bu notta CEH'te adı geçen ve lab'da kullanılan araçlar var.

---

## Nmap: nbstat.nse

Nmap'in `nbstat` scripti hedefin NetBIOS adını, oturum açmış kullanıcıyı ve MAC adresini çeker. Script 137/UDP'yi sorguladığı için UDP taraması ile birlikte kullanmak en doğrusudur:

```bash
sudo nmap -sU -p 137 --script nbstat.nse 10.10.10.10
sudo nmap -sV -v --script nbstat.nse 10.10.10.10          # CEH lab'ındaki kullanım
sudo nmap -sU -p 137 --script nbstat.nse --script-args nbstat.verbose 10.10.10.10   # tüm isim tablosu
```

Örnek çıktı:

```
Host script results:
| nbstat: NetBIOS name: HOST01, NetBIOS user: <unknown>, NetBIOS MAC: 00:0c:29:aa:bb:cc (VMware)
| Names:
|   HOST01<00>           Flags: <unique><active>
|   CORP<00>             Flags: <group><active>
|_  HOST01<20>           Flags: <unique><active>
```

---

## nbtscan

`nbtscan`, bir IP aralığındaki tüm makinelere NetBIOS isim sorgusu gönderip sonuçları tek tabloda verir. `nbtstat`'ın subnet'e uygulanmış hali gibi düşünülebilir.

```bash
nbtscan 10.10.10.0/24              # subnet taraması
nbtscan -r 10.10.10.0/24           # kaynak port olarak 137 kullan (bazı eski Windows'lar için)
nbtscan -v 10.10.10.10             # tek host, tüm isim tablosu
```

Örnek çıktı:

```
IP address       NetBIOS Name     Server    User             MAC address
------------------------------------------------------------------------------
10.10.10.10      HOST01           <server>  <unknown>        00:0c:29:aa:bb:cc
10.10.10.20      WS-042           <server>  <unknown>        00:0c:29:dd:ee:ff
```

`Server` sütununda `<server>` yazması, makinede `<20>` (Server servisi) kaydı olduğunu, yani paylaşım açılabileceğini gösterir.

---

## Metasploit

```bash
msf6 > use auxiliary/scanner/netbios/nbname
msf6 > set RHOSTS 10.10.10.0/24
msf6 > run
```

Sonuçlar Metasploit veritabanına yazılır ve sonraki modüllerde (SMB enumeration, exploitation) doğrudan kullanılabilir.

---

## GUI araçları

CEH'te adı geçen, "hangi araç ne yapar" sorusuyla karşına çıkabilecek Windows araçları:

| Araç | Öne çıkan özelliği |
|------|-------------------|
| **NetBIOS Enumerator** | IP aralığı verilir; makine adı, kullanıcı, workgroup, MAC ve paylaşımları ağaç yapısında listeler |
| **Global Network Inventory** | Ajan kurmadan uzak makinelerden donanım, yazılım, kullanıcı ve paylaşım envanteri çıkarır |
| **Advanced IP Scanner** | Yerel ağdaki cihazları, paylaşımları ve NetBIOS adlarını hızlıca listeler |
| **Hyena** | Windows domain'indeki kullanıcıları, grupları, paylaşımları ve servisleri tek arayüzde yönetir/listeler |
| **Nsauditor Network Security Auditor** | NetBIOS dahil birçok servisi denetleyen ağ güvenlik tarayıcısı |

---

## PsTools ile kullanıcı hesaplarını listeleme

**PsTools**, Microsoft Sysinternals'ın uzak Windows makineleri komut satırından yönetmek için hazırladığı araç setidir. CEH bunları "Enumerating User Accounts" başlığı altında işler. Çoğu araç uzak makinede yetkili bir hesapla çalışır (`-u` kullanıcı, `-p` parola).

| Araç | Ne yapar |
|------|----------|
| **PsExec** | Uzak makinede komut/süreç çalıştırır |
| **PsFile** | Uzaktan açılmış dosyaları gösterir |
| **PsGetSid** | Bir kullanıcının veya bilgisayarın **SID**'ini gösterir |
| **PsKill** | Uzak makinede süreç sonlandırır |
| **PsInfo** | Sistem bilgisini gösterir (OS sürümü, uptime, donanım, yamalar) |
| **PsList** | Süreçleri listeler |
| **PsLoggedOn** | Makinede yerel olarak ve paylaşımlar üzerinden **oturum açmış kullanıcıları** gösterir |
| **PsLogList** | Olay günlüklerini (event log) okur |
| **PsPasswd** | Hesap parolası değiştirir |
| **PsShutdown** | Makineyi kapatır veya yeniden başlatır |

Enumeration için en sık kullanılanlar:

```
psloggedon \\HOST01                                   # kimler oturum açmış?
psinfo \\HOST01 -u CORP\kullanici -p Parola           # sistem bilgisi
psgetsid \\HOST01 Administrator                       # kullanıcının SID'i
```

> **Not:** `PsLoggedOn` çıktısı, hangi makinede hangi yetkili kullanıcının oturumunun açık olduğunu gösterir. Bu bilgi ileride credential dumping için doğru makineyi seçmekte kullanılır.

---

## Lab'da dene

Windows hedefli bir lab'da (RedOps ortamı veya TryHackMe/HTB Windows makineleri) şu sırayı izle:

1. `nbtscan 10.10.10.0/24` ile subnet'teki NetBIOS makinelerini bul.
2. `<server>` işaretli hostları `nmap --script nbstat.nse` ile detaylandır.
3. `nmblookup -A` veya `nbtstat -A` ile isim tablosunu oku, domain controller'ı tespit et.
4. Windows saldırı makinesinden `net view \\<host> /ALL` ile paylaşımları listele.
5. Null session dene; başarılıysa SMB enumeration'a geç.

---

## Özet

- **Nmap** `nbstat.nse`: tek komutla NetBIOS adı, kullanıcı ve MAC.
- **nbtscan**: subnet genelinde NetBIOS taraması, `<server>` sütunu paylaşım servisini gösterir.
- **Metasploit** `auxiliary/scanner/netbios/nbname`: sonuçları veritabanına yazar.
- GUI araçları: **NetBIOS Enumerator, Global Network Inventory, Advanced IP Scanner, Hyena, Nsauditor**.
- **PsTools** (özellikle PsLoggedOn, PsInfo, PsGetSid) ile uzak makinedeki kullanıcı ve sistem bilgisi çekilir.

---

Devamı:
- [NetBIOS Enumeration Nedir](00-Nedir.md)
- [nbtstat ve net Komutları](01-nbtstat-ve-net-Komutlari.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
