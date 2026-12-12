# NetBIOS Enumeration Nedir

NetBIOS (Network Basic Input/Output System), yerel ağdaki bilgisayarların birbirini **isimle** bulmasını ve birbirleriyle iletişim kurmasını sağlayan eski bir API'dir. Bugün NetBIOS, TCP/IP üzerinde çalışır (**NetBT**, NetBIOS over TCP/IP) ve Windows ağlarında dosya ve yazıcı paylaşımının altyapısında hâlâ yer alır.

NetBIOS enumeration, bu servisi sorgulayarak hedef hakkında bilgi çıkarmaktır. Saldırgan bu yolla şunları elde edebilir:

- Domain'deki **bilgisayarların listesi**
- Makinelerdeki **paylaşımlar** (shares)
- Domain/workgroup adı ve makinenin rolü (domain controller, master browser vb.)
- Politikalar ve parola bilgileri
- Oturum açmış kullanıcılar

Paylaşım izinleri zayıf ayarlanmışsa saldırgan, paylaşılan klasörlerdeki dosyaları okuyabilir, hatta değiştirebilir.

---

## NetBIOS servisleri ve portları

| Port | Protokol | Servis | Görevi |
|------|----------|--------|--------|
| **137** | UDP | Name Service (NBNS) | İsim kaydı ve isim çözümleme |
| **138** | UDP | Datagram Service | Bağlantısız mesajlaşma, browser duyuruları |
| **139** | TCP | Session Service | Bağlantı odaklı iletişim, SMB over NetBIOS |

NetBIOS enumeration'ın asıl hedefi **137/UDP**'dir: isim tablosu bu servisten sorgulanır. Paylaşım ve kullanıcı bilgileri ise **139/TCP** (ve modern sistemlerde **445/TCP**) üzerinden SMB ile çekilir.

---

## NetBIOS adı

Bir NetBIOS adı **16 karakterlik** ASCII bir dizedir:

- İlk **15 karakter** cihazın adıdır (kısa olan adlar boşlukla doldurulur).
- **16. karakter** (suffix) adın hangi servisi veya kayıt türünü temsil ettiğini gösterir ve hexadecimal yazılır.

Aynı makine birden fazla NetBIOS adı kaydeder: biri iş istasyonu servisi için, biri dosya sunucusu servisi için, biri domain üyeliği için vb. Bu yüzden bir makinenin isim tablosu, o makinede **hangi servislerin çalıştığını ve ağdaki rolünü** doğrudan gösterir.

Ad türleri:

- **UNIQUE:** Ağda yalnızca bir makineye ait olabilen ad (örn. hostname).
- **GROUP:** Birden fazla makinenin paylaştığı ad (örn. domain veya workgroup adı).

---

## Önemli suffix'ler

| Ad | Suffix | Tür | Anlamı |
|----|--------|-----|--------|
| `<host name>` | `<00>` | UNIQUE | Hostname (Workstation Service) |
| `<domain>` | `<00>` | GROUP | Domain / workgroup adı |
| `<host name>` | `<03>` | UNIQUE | Messenger servisi çalışıyor |
| `<user name>` | `<03>` | UNIQUE | Messenger servisine kayıtlı oturum açmış kullanıcı |
| `<host name>` | `<20>` | UNIQUE | **Server servisi** çalışıyor (dosya/yazıcı paylaşımı açık) |
| `<domain>` | `<1B>` | UNIQUE | Domain master browser (domain'in **PDC**'si) |
| `<domain>` | `<1C>` | GROUP | Domain controller'lar |
| `<domain>` | `<1D>` | GROUP | Subnet'in master browser'ı |
| `<domain>` | `<1E>` | GROUP | Browser seçimine katılan makineler |

Saldırgan açısından en kritik satırlar:

- **`<20>`** görünüyorsa makinede paylaşım açılmış olabilir; SMB enumeration için hedeftir.
- **`<1B>`** veya **`<1C>`** görünüyorsa makine bir **domain controller**'dır.
- **`<03>`** kaydında hostname dışında bir ad varsa bu, makinede oturum açmış **kullanıcının adı** olabilir.

> **Sınav notu:** CEH'te en sık sorulan suffix'ler `<00>` (hostname/domain), `<03>` (messenger), `<20>` (server servisi) ve `<1B>` (domain master browser, PDC) değerleridir.

---

## Null session

Null session, Windows'ta **kullanıcı adı ve parola olmadan** `IPC$` paylaşımına açılan anonim oturumdur:

```
net use \\10.10.10.10\IPC$ "" /u:""
```

Eski Windows sürümlerinde (NT, 2000, XP/2003 varsayılan ayarları) bu oturumla kullanıcı listesi, grup listesi, paylaşımlar ve parola politikası okunabiliyordu. Modern Windows sürümlerinde anonim erişim varsayılan olarak büyük ölçüde kısıtlıdır, ancak yanlış yapılandırılmış veya eski sistemlerde hâlâ karşılaşılır. Bu yüzden NetBIOS/SMB enumeration'da ilk denenecek şeylerden biridir.

---

## Saldırı akışı

1. Scanning ile `137/UDP`, `139/TCP` veya `445/TCP` açık hostları bul.
2. Hostların NetBIOS isim tablosunu sorgula (`nbtstat`, `nmblookup`, `nbtscan`, Nmap NSE).
3. Suffix'lere bakarak makine rollerini çıkar: domain controller, dosya sunucusu, oturum açmış kullanıcı.
4. Paylaşımları listele (`net view`).
5. Null session dene; açılırsa kullanıcı ve grup listesini çek.
6. Elde edilen kullanıcı adlarını parola saldırıları ve sonraki aşamalar için kaydet.

---

## Özet

- NetBIOS, Windows ağlarında isimle iletişimi sağlar; **137/UDP** isim, **138/UDP** datagram, **139/TCP** oturum servisidir.
- NetBIOS adı 16 karakterdir: 15 karakter ad + 1 karakter **suffix**. Suffix, servisi ve makinenin rolünü gösterir.
- `<20>` paylaşım servisini, `<1B>`/`<1C>` domain controller'ı, `<03>` oturum açmış kullanıcıyı ele verebilir.
- **Null session** (`IPC$`'ye anonim oturum) açılabiliyorsa kullanıcılar, gruplar ve paylaşımlar çekilebilir.

---

Devamı:
- [nbtstat ve net Komutları](01-nbtstat-ve-net-Komutlari.md)
- [NetBIOS Enumeration Araçları](02-NetBIOS-Enumeration-Araclari.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
