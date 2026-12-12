# nbtstat ve net Komutları

NetBIOS enumeration için ek bir araç kurmaya gerek yoktur: Windows'un kendi komut satırı araçları **`nbtstat`** ve **`net`** bu işin temelini oluşturur. CEH sınavında bu komutların parametreleri, özellikle `nbtstat`'ın büyük/küçük harfe duyarlı bayrakları sıkça sorulur.

---

## nbtstat

`nbtstat`, NetBIOS over TCP/IP (NetBT) istatistiklerini, yerel ve uzak makinelerin NetBIOS isim tablolarını ve NetBIOS isim önbelleğini gösterir. Bayraklar **büyük/küçük harfe duyarlıdır**: `-a` ile `-A`, `-r` ile `-R`, `-s` ile `-S` farklı işler yapar.

| Bayrak | Ne yapar |
|--------|----------|
| `-a <ad>` | Uzak makinenin isim tablosunu **makine adıyla** sorgular |
| `-A <IP>` | Uzak makinenin isim tablosunu **IP adresiyle** sorgular |
| `-c` | NetBIOS **isim önbelleğini** (cache) ve çözümlenen IP'leri listeler |
| `-n` | **Yerel** makinenin kayıtlı NetBIOS adlarını listeler |
| `-r` | Broadcast veya WINS ile çözümlenen ad istatistiklerini gösterir |
| `-R` | Önbelleği temizler ve `LMHOSTS` dosyasından yeniden yükler |
| `-RR` | Yerel adları WINS sunucusunda bırakıp yeniden kaydeder |
| `-S` | Oturum tablosunu hedef **IP adresleriyle** listeler |
| `-s` | Oturum tablosunu IP'leri **adlara çevirerek** listeler |

Kolay hatırlama yolu: **küçük `a` = ad (name), büyük `A` = adres (IP)**.

### Uzak makinenin isim tablosu

```
nbtstat -A 10.10.10.10
```

Örnek çıktı:

```
           NetBIOS Remote Machine Name Table

       Name               Type         Status
    ---------------------------------------------
    HOST01         <00>  UNIQUE      Registered
    CORP           <00>  GROUP       Registered
    HOST01         <20>  UNIQUE      Registered
    CORP           <1C>  GROUP       Registered
    CORP           <1B>  UNIQUE      Registered

    MAC Address = 00-0C-29-AA-BB-CC
```

Bu çıktıdan şunlar okunur:

- Makine adı `HOST01`, domain adı `CORP`.
- `<20>` var: Server servisi çalışıyor, paylaşım olabilir.
- `<1C>` ve `<1B>` var: bu makine **domain controller** ve domain'in PDC'si.
- MAC adresi de çıktıda yer alır.

### Önbellek ve oturumlar

```
nbtstat -c          # daha önce çözümlenmiş adlar ve IP'leri
nbtstat -S          # aktif NetBIOS oturumları (IP ile)
nbtstat -s          # aktif NetBIOS oturumları (adla)
```

Ele geçirilmiş bir makinede `-c` ve `-S` çıktıları, o makinenin son zamanlarda konuştuğu diğer makineleri gösterir. Bu da yanal hareket (lateral movement) için hedef listesi demektir.

---

## Linux karşılığı: nmblookup

Linux'ta aynı sorgu Samba paketindeki `nmblookup` ile yapılır:

```bash
nmblookup -A 10.10.10.10
```

Çıktı `nbtstat -A` ile aynı mantıktadır: adlar, suffix'ler, UNIQUE/GROUP türleri ve MAC adresi.

---

## net view: paylaşımları listeleme

`net view`, ağdaki makineleri ve paylaşımları listeler. CEH'te "Enumerating Shared Resources Using Net View" başlığı altında geçer.

```
net view \\HOST01 /ALL          # HOST01 üzerindeki tüm paylaşımlar (gizli $ paylaşımlar dahil)
net view \\10.10.10.10          # IP ile aynı sorgu
net view /domain                # ağda görünen domain'ler
net view /domain:CORP           # CORP domain'indeki makineler
```

`/ALL` parametresi `C$`, `ADMIN$`, `IPC$` gibi sonu `$` ile biten **gizli (administrative) paylaşımları** da gösterir.

---

## net use: null session ve paylaşıma bağlanma

```
net use \\10.10.10.10\IPC$ "" /u:""          # null session denemesi (boş parola, boş kullanıcı)
net use Z: \\10.10.10.10\Paylasim            # paylaşımı Z: sürücüsü olarak bağla
net use                                       # mevcut bağlantıları listele
net use \\10.10.10.10\IPC$ /delete            # bağlantıyı kapat
```

Null session `The command completed successfully` ile dönerse, sonraki adımda kullanıcı ve paylaşım bilgileri bu oturum üzerinden sorgulanabilir.

---

## Domain'de kullanıcı ve grup listeleme

Domain'e bağlı bir makinede, herhangi bir domain kullanıcısıyla çalıştırılabilir:

```
net user /domain                          # domain kullanıcıları
net user kullanici_adi /domain            # tek kullanıcının detayları (gruplar, son oturum, parola tarihi)
net group /domain                         # domain grupları
net group "Domain Admins" /domain         # Domain Admins üyeleri
net localgroup administrators             # yerel Administrators grubu
net accounts /domain                      # parola ve lockout politikası
```

> **Not:** `net accounts /domain` çıktısındaki **Lockout threshold** değeri, password spraying veya brute force yapmadan önce mutlaka kontrol edilmesi gereken değerdir.

---

## Özet

- `nbtstat -A <IP>` uzak isim tablosunu IP ile, `nbtstat -a <ad>` ad ile sorgular. Bayraklar büyük/küçük harfe duyarlıdır.
- `-c` önbelleği, `-n` yerel adları, `-S`/`-s` oturumları gösterir.
- Linux'ta karşılığı `nmblookup -A <IP>`.
- `net view \\<host> /ALL` gizli paylaşımlar dahil paylaşımları listeler.
- `net use \\<IP>\IPC$ "" /u:""` null session denemesidir.
- `net user`, `net group`, `net accounts` ile domain kullanıcıları, grupları ve parola politikası çekilir.

---

Devamı:
- [NetBIOS Enumeration Nedir](00-Nedir.md)
- [NetBIOS Enumeration Araçları](02-NetBIOS-Enumeration-Araclari.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
