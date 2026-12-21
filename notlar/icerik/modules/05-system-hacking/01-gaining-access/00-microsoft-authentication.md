# Microsoft Authentication (SAM / NTLM / Kerberos)

> **Durum:** ✅ İşlendi  ·  **Kaynak:** CEH v13 Module 06 (s. 5–11)
> **Kapsam:** Windows'un üç kimlik doğrulama mekanizması — sonraki tüm parola/kimlik saldırılarının temeli

---

Bir kullanıcı Windows'a giriş yaptığında kimlik doğrulama bir dizi adımla yapılır. Windows üç mekanizma kullanır: parolaların saklandığı **SAM veritabanı**, eski ama hâlâ karşılaşılan **NTLM** protokolü ve modern, varsayılan **Kerberos** protokolü. Bu üçünü anlamak, modülün ilerleyen kısmındaki tüm parola/kimlik saldırılarının (Pass-the-Hash, NTLM relay, Kerberoasting, AS-REP Roasting) ön şartıdır.

## 1) SAM — Security Accounts Manager Database

**Ne işe yarar:** Windows, yerel kullanıcı hesaplarını ve parolalarını **hash'lenmiş** (tek yönlü) biçimde SAM veritabanında saklar; domain ortamında bu görevi Active Directory veritabanı üstlenir. Parola hiçbir zaman düz metin tutulmaz — sadece hash'i saklanır, çünkü hash tek yönlüdür ve geri çevrilemez.

**Nerede durur (Sınav notu):**
- Dosya yolu: `%SystemRoot%\system32\config\SAM`
- Registry hive: `HKEY_LOCAL_MACHINE\SAM`
- İçeriği: LM ve/veya NTLM hash'leri.

**Neden kolay kopyalanamaz:** SAM bir registry dosyasıdır ve Windows çekirdeği çalışırken onun üzerinde **exclusive (özel) bir dosya kilidi** tutar. Bu kilit yüzünden sistem açıkken dosya kopyalanıp taşınamaz; kilit ancak sistem çöktüğünde (blue screen) veya kapandığında serbest kalır. Bu yüzden saldırganlar hash'leri "online" (sistem açıkken) doğrudan dosyayı kopyalayarak değil, bellekten veya özel dump teknikleriyle alır; sonra offline kırarlar.

**SYSKEY:** Windows NT 4.0 ve sonrasında SAM içindeki hash'ler **SYSKEY** fonksiyonuyla kısmen şifrelenir. Bazı sürümlerde ikincil bir anahtar bu şifrelemeyi o OS kopyasına özgü kılar — yani SAM dosyasını başka makineye taşıyıp açmak kolay değildir.

### LM hash vs NTLM hash (Sınav notu — çok sorulur)

- **LM (LAN Manager) hash** eski ve zayıftır. Zayıflığının nedeni tasarımı: parolayı büyük harfe çevirir, 14 karaktere tamamlar, 7+7 olmak üzere iki parçaya böler ve her parçayı ayrı hash'ler — bu da kırmayı çok kolaylaştırır. Ayrıca **tuzlanmaz (no salt)**.
- **NTLM hash** LM'in yerini alır (supersedes) ve daha güçlüdür, ama o da tuzlanmaz — bu yüzden Pass-the-Hash ve rainbow table saldırılarına açıktır.
- **Vista ve sonrası** LM hash'leri varsayılan olarak kapatır; yeni sistemlerde LM alanı boştur.
- **14 karakter kuralı:** LM hash 14 karakterden uzun parolalar için hesaplanamaz. Parola 14'ü aşarsa LM alanına, gerçek parolayla ilgisi olmayan ve tüm hesaplarda aynı olan bir **"dummy" (sahte)** değer yazılır. Yani SAM'de boş/aynı görünen LM alanı, parolanın uzun olduğunun işaretidir.

### Hash çıkarma araçları

Hash'leri hedef sistemden çıkaran araçlar (hepsi **administrator yetkisi** ister): **pwdump7, Mimikatz, DSInternals, hashcat, PyCrack.**

**pwdump7** en klasik örnektir: SAM ve SYSTEM dosyalarının ikili (binary) içeriğini okuyup hash'leri çıkarır, korumalı dosyaları bile dump edebilir ve offline çalışabilir. Çıktısı dört alanlıdır ve bu format sınavda tanınmalı:

```
Username : User ID : LM Hash : NTLM Hash
```

Örnek: `Administrator:500:<LM hash>:<NTLM hash>:::` — buradaki **500**, yerleşik Administrator hesabının RID'idir (bunu bilmek enumeration sorularında işe yarar).

## 2) NTLM Authentication

**Ne işe yarar:** NT LAN Manager (NTLM), **challenge/response (meydan okuma–yanıt)** mantığıyla çalışan bir kimlik doğrulama şemasıdır. Mantığı şudur: sunucu istemciye rastgele bir "soru" (challenge) gönderir, istemci bu soruyu parolasının hash'iyle işleyip "cevap" (response) döner; sunucu aynı işlemi kendi tarafında yapıp sonuçları karşılaştırır. Böylece **parola veya hash ağ üzerinden hiç gönderilmeden** doğrulama yapılır.

**İki alt protokol:** NTLM, iki protokolü kapsar — **NTLM authentication protocol** ve **LM (LAN Manager) authentication protocol**. İkisi parolayı SAM'de farklı hash yöntemleriyle saklar.

**Üç yöntem (Sınav notu):** NTLM'in üç challenge–response yöntemi vardır: **LM, NTLMv1 ve NTLMv2.** Üçü de aynı tekniği kullanır; aralarındaki tek fark **şifreleme seviyesidir** (NTLMv2 en güçlüsü). İstemci ve sunucu hangi protokolü kullanacaklarını Microsoft'un **SSP (Security Support Provider)** bileşeni üzerinden anlaşarak (negotiate) belirler.

### NTLM kimlik doğrulama süreci (adım adım)

Bir istemcinin domain controller'a (DC) NTLM ile girişi şöyle işler:

1. İstemci kullanıcı adı ve parolayı giriş penceresine yazar.
2. Windows, girilen parolayı hash algoritmasından geçirip hash'ini üretir.
3. İstemci, **domain adıyla birlikte** bir login isteğini DC'ye gönderir.
4. DC, **16 byte'lık rastgele bir dizi (nonce / challenge)** üretip istemciye yollar.
5. İstemci bu nonce'u **kullanıcı parolasının hash'iyle şifreler** ve DC'ye geri gönderir (response).
6. DC, kendi SAM'inden kullanıcının parola hash'ini alır, aynı nonce'u onunla şifreler ve **kendi ürettiği değerle istemciden geleni karşılaştırır.** Eşleşirse giriş başarılı olur.

Buradaki kilit fikir: ağ üzerinde dolaşan şey parolanın kendisi değil, "nonce'un hash ile şifrelenmiş hali"dir. Bu, dinlemeye karşı bir koruma sağlar ama NTLM'in zayıflıkları (relay, offline cracking) yine de bu akıştan doğar — DC'nin güvendiği tek şey "parola hash'ini bilen taraf" olmaktır, ki Pass-the-Hash tam da bunu istismar eder.

## 3) Kerberos Authentication

**Ne işe yarar:** Kerberos, **secret-key (gizli anahtar) kriptografisi** kullanan modern bir ağ kimlik doğrulama protokolüdür ve Microsoft'un **varsayılan** protokolüdür (NTLM'den daha güçlü). İki büyük avantajı vardır: **mutual authentication** (hem istemci hem sunucu birbirini doğrular, böylece sahte sunucuya bağlanma engellenir) ve mesajların **replay ve eavesdropping'e karşı korunması.**

**Yapı — KDC (Key Distribution Center):** Kerberos, güvenilir üçüncü taraf olan KDC'ye dayanır. KDC iki mantıksal parçadan oluşur:
- **AS (Authentication Server):** Kullanıcının kimliğini ilk doğrulayan sunucu.
- **TGS (Ticket Granting Server):** Servislere erişim için bilet veren sunucu.

Kerberos, kimliği kanıtlamak için **ticket (bilet)** kullanır — parolayı tekrar tekrar sormak yerine.

### Kerberos akışı

1. İstemci → **AS**'ye kimlik doğrulama isteği gönderir.
2. AS → istemciye yanıt döner (başarılıysa bir TGT verir).
3. İstemci → **TGS**'ye belirli bir servis için bilet (service ticket) ister.
4. TGS → istemciye service ticket ile yanıt döner.
5. İstemci → **uygulama sunucusuna** servise erişmek için bu bileti sunar.
6. Uygulama sunucusu → beklenen sunucu olduğunu kanıtlayan yanıtı döner (mutual auth).

### Kritik kavramlar (Sınav notu)

- **TGT (Ticket-Granting Ticket):** AS'nin ilk doğrulamadan sonra kullanıcıya verdiği "ana bilet". Kullanıcı bununla, parolasını tekrar girmeden farklı servisler için TGS'den bilet alabilir.
- **SSO (Single Sign-On):** TGT sayesinde kullanıcı bir kez doğrulanır, sonra yetkili servislere parola girmeden erişir.
- **KDC ile uygulama sunucusu arasında doğrudan iletişim yoktur.** Service ticket'lar TGS tarafından üretilse de servise **yalnızca istemci üzerinden** ulaşır. Bu tasarım, Kerberoasting saldırısının neden mümkün olduğunu anlamak için önemlidir.

## Üç mekanizmanın karşılaştırması

| Mekanizma | Rolü | Kritik nokta | İlgili saldırılar |
|---|---|---|---|
| **SAM** | Hash'li parolaları saklar | `config\SAM` + `HKLM\SAM`, SYSKEY ile şifreli, çalışırken kilitli | Hash dumping, offline cracking |
| **NTLM** | Challenge/response doğrulama | LM/NTLMv1/NTLMv2, 16-byte nonce, tuzlanmaz hash | Pass-the-Hash, NTLM relay |
| **Kerberos** | Varsayılan, güçlü, mutual auth | KDC (AS+TGS), TGT, SSO, ticket tabanlı | Kerberoasting, AS-REP Roasting |

**Bölüm özeti:** SAM "parola nerede ve nasıl saklanıyor"u, NTLM "eski doğrulama nasıl çalışıyor ve neden zayıf"ı, Kerberos "modern doğrulama nasıl çalışıyor"u anlatır. Sonraki bölümdeki saldırılar bu üç temelin zayıf noktalarını hedefler.
