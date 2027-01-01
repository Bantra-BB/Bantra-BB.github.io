# Kerberos Saldırıları (Cracking Kerberos)

Kerberos, ağ cihazlarında en yaygın kullanılan kimlik doğrulama protokolüdür; bu yaygınlık onu saldırı hedefi yapar. Saldırılar iki ana yolla özetlenir: **TGS kırma → Kerberoasting** ve **TGT kırma → AS-REP Roasting**. Bunlara bilet yeniden kullanımı olan **Pass-the-Ticket** eklenir.

> **Temel kavramlar (kısa):**
> - **KDC (Key Distribution Center):** Kerberos'un güvenilir üçüncü tarafı; **AS + TGS**'ten oluşur. Domain controller üzerinde çalışır.
> - **AS (Authentication Server):** Kullanıcıyı ilk doğrulayıp **TGT** veren sunucu.
> - **TGS (Ticket Granting Server/Service):** TGT karşılığında **servis bileti (ST)** veren sunucu.
> - **TGT (Ticket Granting Ticket):** İlk doğrulama sonrası verilen "ana bilet"; **krbtgt** hesabının hash'iyle şifrelenir.
> - **ST / TGS ticket (Service Ticket):** Belirli bir servise erişim bileti; **servis hesabının parola hash'iyle** şifrelenir.
> - **SPN (Service Principal Name):** Bir servis hesabını tanımlayan benzersiz isim; Kerberoasting hedeflerini buradan bulur.
> - **KRBTGT:** KDC'nin TGT'leri şifrelediği özel hesap; bu hesabın hash'i **Golden Ticket**'ın anahtarıdır.
> - **Pre-authentication:** Kullanıcının TGT istemeden önce parola hash'iyle kimliğini kanıtlaması; offline parola tahminini engeller (varsayılan açık).
> - **RC4:** Zayıf ve hızlı kırılabilen şifreleme tipi; Kerberoasting'de tercih edilir.

---

## AS-REP Roasting (TGT Kırma)

### Nedir?

Hesap ayarlarında **"Do not require Kerberos preauthentication"** seçeneği açık olan kullanıcıları hedefler. Kerberos'ta pre-authentication **varsayılan olarak açıktır** ve offline parola tahmin saldırılarını engeller; bu yüzden saldırganın önce **pre-auth'u kapalı** hesapları bulması gerekir.

Bu saldırıya açık hesaplarda saldırgan, **hedef kullanıcının parolasını bilmeden** o hesap için DC'den bir **TGT (AS-REP)** isteyebilir. DC, istenen kullanıcının **parola hash'iyle şifrelenmiş** bir TGT döner. Saldırgan bu mesajı yakalayıp **offline** kırarak kullanıcının parolasını elde eder; ardından yetkisiz erişim, lateral movement veya (hesap yetkiliyse) yetki yükseltme yapar.

Saldırı **aktif** (saldırgan kullanıcı için AS-REP mesajı üretir) veya **pasif** (bir AS-REP mesajını gözlemler) yapılabilir. Ön koşullar: pre-auth'un kapalı olması, DC'ye bağlantı ve zafiyetli hesapları bulmayı kolaylaştıran opsiyonel bir domain hesabı.

### Metodoloji

1. Saldırgan AD'yi tarayıp **pre-authentication gerektirmeyen** hesapları bulur.
2. Bulunan her hesap için DC'ye bir **AS (Authentication Service) isteği** gönderir.
3. DC şifreli TGT döner; saldırgan bunu AS-REP yanıtından **GetNPUsers.py veya Rubeus** gibi araçlarla çıkarır (yanıt kullanıcının parola hash'iyle şifrelidir).
4. Çıkarılan hash **offline** (hashcat/John) kırılarak kullanıcının parolası elde edilir.

---

## Kerberoasting (TGS Kırma)

### Nedir?

AD ortamındaki **servis hesaplarının** parola hash'lerini elde edip kırmayı hedefler. Servis hesapları **SPN** ile tanımlanır. Saldırgan, **geçerli domain kimlik bilgisine sahip herhangi bir kullanıcı** ile servis hesapları için **TGS biletleri** isteyebilir. Bu biletlerin bir kısmı servis hesabının parola hash'iyle ve **RC4 algoritmasıyla** şifrelenir. Saldırgan biletleri bellekten veya ağ trafiğinden çıkarır ve **offline** kırarak servis hesabının parolasını ele geçirir.

Bu saldırı özellikle tehlikelidir çünkü **özel yetki gerektirmez** — geçerli domain kimlik bilgisine sahip herhangi bir kullanıcı yapabilir. Servis hesapları genellikle **yüksek yetkili** olduğundan, parolaları kırıldığında yetki yükseltme ve lateral movement için güçlü bir sıçrama noktası olur.

### Metodoloji

1. Saldırgan meşru bir hesapla Kerberos domainine kimlik doğrulayıp bir **TGT** alır.
2. Bu TGT'yi kullanarak servis hesapları için **TGS biletleri** ister (biletler servis hesabının hash'iyle şifrelidir).
3. Biletler verilince **Rubeus** gibi araçlarla çıkarılır. (Çıktıda `RC4_HMAC_DEFAULT` görünür; RC4 tercih edilir çünkü kırması hızlıdır.)
4. Hash'ler **offline** (hashcat/John) kırılarak servis hesabının açık parolası elde edilir.

> **AS-REP vs Kerberoast:** AS-REP Roasting **TGT** kırar ve **pre-auth kapalı** hesapları hedefler. Kerberoasting **TGS** kırar ve **SPN'li servis hesaplarını** hedefler; geçerli bir domain kullanıcısı yeterlidir.

---

## Pass-the-Ticket

### Nedir?

Kerberos biletlerini kullanarak **parola bilgisine ihtiyaç duymadan** kimlik doğrulama tekniğidir. Kerberos kullanıcının her servis için parola girmeden uzak sunuculara erişmesine izin verdiğinden, saldırgan **credential dumping araçlarıyla** meşru hesapların Kerberos biletlerini dump eder ve bunları yeniden kullanır.

Erişim seviyesine göre **TGT** veya **ST (Service Ticket)** yakalanabilir: **ST** belirli bir kaynağa erişim verir; **TGT** ise TGS'ye gidip istenen servisler için ST alınmasını sağlar (daha güçlü).

İki özel bilet türü burada geçer:
- **Silver Ticket:** Kerberos kullanan **belirli bir servis** için kullanılır; o servisi çağırıp sistemine erişmeyi sağlar. (Kapsam dar — tek servis, servis hesabı hash'i ile.)
- **Golden Ticket:** Domainin **KDC KRBTGT NTLM hash'iyle** elde edilir ve AD'deki **herhangi bir profil için TGT üretmeye** izin verir. (Kapsam çok geniş — tüm domain.)

**Saldırının başlatılması:** saldırgan ST/TGT'yi ya **son kullanıcı makinesinden** çalıp geçerli kullanıcı gibi görünür, ya da **ele geçirilmiş bir AS'ten** çalar. Bileti aldıktan sonra ağ servislerine yetkisiz erişir ve ek yetki/kritik veri arar.

> Silver/Golden Ticket, "Domain Dominance" bölümünde daha derin işlenir; burada Pass-the-Ticket kapsamında bilet türü olarak geçer.

---

## Savunma

- **Güçlü servis hesabı parolaları:** 25+ karakter rastgele parola; mümkünse **gMSA** (otomatik yönetilen, ~120 karakter, periyodik değişen) — Kerberoasting'i pratikte etkisiz kılar.
- **RC4'ü devre dışı bırak, AES zorla** — hızlı kırılan RC4 biletlerini ortadan kaldırır.
- **Pre-authentication'ı her hesapta açık tut** — AS-REP Roasting'i engeller.
- **KRBTGT hash'ini koru ve periyodik resetle** — Golden Ticket riskini azaltır; servis hesaplarına **least privilege** uygula (Silver Ticket etkisini sınırlar).
- **İzleme:** anormal TGT/TGS istekleri (**Event ID 4768 / 4769**), özellikle RC4 (0x17) tipiyle; honeypot/canary SPN ile sahte servis hesabına gelen bilet taleplerini yakala.

## Önemli Noktalar

- **Kerberoasting = TGS kırma** · **AS-REP Roasting = TGT kırma**
- AS-REP: pre-auth **kapalı** hesaplar; parola bilmeden TGT iste → offline kır
- Kerberoast: **SPN'li servis hesapları**; TGS **RC4** ile şifreli; **özel yetki gerekmez**
- Pass-the-Ticket: bileti **çal + yeniden kullan, parola yok**; ST = tek kaynak, TGT = TGS'den ST al
- **Silver Ticket** = tek servis (servis hesabı hash'i) · **Golden Ticket** = tüm domain (**KRBTGT** hash'i)
