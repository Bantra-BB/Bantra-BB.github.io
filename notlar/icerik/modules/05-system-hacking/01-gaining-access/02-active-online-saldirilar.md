# Active Online Saldırılar

Active online saldırılar, saldırganın parolayı ele geçirmek için **hedef makineyle doğrudan iletişim kurduğu** parola saldırısı ailesidir. Yönetici seviyesinde erişim kazanmanın en yaygın yollarından biridir; ancak her deneme hedefe ulaştığı için **loglanabilir ve hesap kilitlenmesini tetikleyebilir**. Pasif (dinleme) ve offline (hash'i uzakta kırma) saldırılardan temel farkı budur: burada saldırgan "konuşur".

Kategori geniştir; üç mantıksal grupta düşünmek en sağlıklısıdır: aday parola üretip **deneyen** saldırılar, kimlik bilgisini **yakalayıp yeniden kullanan** saldırılar ve **Kerberos'a özel** saldırılar.

| Grup | Saldırılar | Ortak mantık |
|------|-----------|--------------|
| **Parola deneme** | Dictionary, Brute-Force, Rule-based (Hybrid/Syllable), Mask, Combinator, PRINCE, Toggle-Case, Markov, GPU-based, Password Guessing, Password Spraying | Aday parolalar üretilip denenir |
| **Kimlik yakalama/yeniden kullanım** | Trojan/Spyware/Keylogger, Hash Injection / Pass-the-Hash, LLMNR/NBT-NS Poisoning, Internal Monologue, NTLM Relay | Parola tahmin edilmez; hash veya doğrulama trafiği ele geçirilir |
| **Kerberos saldırıları** | AS-REP Roasting, Kerberoasting, Pass-the-Ticket | Kerberos biletleri istismar edilir |

---

## Parola Deneme Ailesi

Bu saldırılar aday parolayı **üretme stratejisine** göre ayrışır:

- **Dictionary:** Hazır kelime listesi (ör. `rockyou.txt`) denenir. Passphrase kullanan sistemlerde işe yaramaz.
- **Brute-Force:** Tüm olası karakter kombinasyonları denenir. Garantili ama yavaş; ortalama olarak olasılıkların yarısında parola bulunur.
- **Rule-based:** Parola hakkında bilgi varsa (uzunluk, sembol kullanımı) kurallarla daraltılır. İki alt yöntemi vardır — **Hybrid** (sözlük kelimesine rakam/sembol ekleme: `system` → `system1`) ve **Syllable** (parola gerçek kelime değilse hece kombinasyonları).
- **Mask:** Parolanın bilinen desenine göre (ör. "3 küçük harf + 3 rakam") brute-force keyspace'ini daraltır.
- **Combinator:** İki sözlüğün girdilerini birleştirir (100 × 70 = 7000 kelime).
- **PRINCE:** Tek sözlükten kelime zincirleri kurar (combinator'ın gelişmişi).
- **Toggle-Case:** Bir kelimenin tüm büyük/küçük harf kombinasyonlarını dener.
- **Markov-Chain:** Parola veritabanını n-gram'lara bölüp yeni bir alfabe türetir.
- **GPU-based:** GPU'nun paralel işlem gücüyle ve side-channel sızıntısıyla kırar.
- **Password Guessing:** Toplanan bilgiden olası parolalar olasılığa göre sıralanıp manuel denenir.
- **Password Spraying:** Bir/az sayıda yaygın parolayı aynı anda birçok hesapta dener; amaç kilitlenme eşiğinin altında kalıp **hesap kilitlenmesini tetiklememektir**.

> **Kritik ayrım:** Brute-force = *tek hesap, çok parola* (kilitlenme riski yüksek). Spraying = *çok hesap, az parola* (kilitlenmeden geniş tarama).

### Temsili komutlar

```bash
# Dictionary + kural ile özel sözlük üretip NTLM kır
john --wordlist=rockyou.txt --rules --stdout > custom.txt
john --rules --wordlist=custom.txt --format=NT ntlm_hashes.txt

# Mask: desen biliniyorsa çok daha hızlı
hashcat -m 1000 -a 3 ntlm_hashes.txt ?l?l?l?d?d?d

# Combinator: iki sözlüğü birleştir
hashcat -m 1000 -a 1 ntlm_hashes.txt wordlist1.txt wordlist2.txt

# Password spraying: tek parola, çok hesap (kilitlenmeden)
crackmapexec smb 10.10.10.0/24 -u users.txt -p 'Sezon2025!' --continue-on-success
```

---

## Kimlik Yakalama / Yeniden Kullanım Ailesi

Bu saldırılar parolayı tahmin etmez; hash'i veya kimlik doğrulama trafiğini ele geçirip kullanır.

- **Trojan / Spyware / Keylogger:** Kurbana bulaşan zararlı yazılım arka planda credential toplayıp saldırgana yollar.
- **Hash Injection / Pass-the-Hash (PtH):** Ele geçirilen **LM/NTLM hash'i** yerel oturuma enjekte edilip ağ kaynaklarına kimlik doğrulanır. Hash'i kırmaya gerek yoktur — hash parola yerine geçer. NTLM/LM kullanan her sistem açıktır; Windows, SSO nedeniyle daha savunmasızdır. Detay: [Pass-the-Hash](../pass-the-hash/00-giris.md)
- **LLMNR/NBT-NS Poisoning:** DNS başarısız olunca devreye giren isim çözme mekanizmalarına sahte yanıt verilerek kurbanın **NetNTLMv2** hash'i yakalanır, sonra offline kırılır. Detay: [LLMNR/NBT-NS Poisoning](../llmnr-nbtns-poisoning/00-giris.md)
- **Internal Monologue:** **LSASS'a dokunmadan**, yerel **SSPI** üzerinden NetNTLM yanıtı hesaplatılır; böylece Credential Guard ve antivirüs atlatılır.
- **NTLM Relay:** NTLM kimlik doğrulaması araya girilip **başka bir sunucuya iletilir (relay)**; hash kırılmak zorunda değildir, doğrudan iletilir.

> **PtH vs NTLM Relay:** PtH ele geçirilmiş hash'i *enjekte eder*; NTLM Relay doğrulama trafiğini *araya girip iletir*. İkisi de hash'i kırmaz.

### Temsili komutlar

```bash
# Pass-the-Hash: hash'le uzak makinede kimlik doğrula
crackmapexec smb 10.10.10.10 -u Administrator -H <NTLM_HASH>

# LLMNR/NBT-NS poisoning: dinle, zehirle, NetNTLMv2 yakala → offline kır
responder -I eth0 -wv
hashcat -m 5600 netntlmv2.txt rockyou.txt

# NTLM Relay: doğrulamayı başka hedefe ilet
ntlmrelayx.py -tf targets.txt -smb2support
```

LLMNR akışı: kurban yanlış yazılmış bir host'u (ör. `\\DtaServr`) arar → DNS başarısız → kurban ağa broadcast atar → saldırgan "o host benim" der → kurban NetNTLMv2 hash'ini gönderir.

---

## Kerberos Saldırıları

Portlar ve biletler farklıdır; üçünü ayırmak önemlidir:

| Saldırı | Hedef | Ne yapar |
|---------|-------|----------|
| **AS-REP Roasting** | Pre-authentication **kapalı** hesaplar | Hesabın **TGT**'sini (AS-REP) alıp offline kırar |
| **Kerberoasting** | **SPN**'li servis hesapları | **TGS** biletini alıp offline kırar (geçerli bir domain kullanıcısı yeterli) |
| **Pass-the-Ticket** | Çalınan bilet | ST/TGT'yi **parola olmadan yeniden kullanır** (kırma yok) |

```bash
# AS-REP Roasting — pre-auth kapalı hesapların TGT'sini çıkar
GetNPUsers.py domain.local/ -usersfile users.txt -no-pass -dc-ip 10.10.10.10

# Kerberoasting — SPN'li hesapların TGS biletini iste
GetUserSPNs.py domain.local/kullanici:parola -dc-ip 10.10.10.10 -request -outputfile tgs.txt
```

Detay: [AS-REP Roasting](../as-rep-roasting/00-giris.md) · [Kerberoasting](../kerberoasting/00-Kerberoasting-Nedir.md)

> **Önemli ayrım:** AS-REP Roasting pre-auth kapalı hesapları hedefler ve **TGT** kırar; Kerberoasting SPN'li servis hesaplarını hedefler ve **TGS** kırar. Pass-the-Ticket ise kırma değil, biletin yeniden kullanımıdır.

---

## Tespit

**Brute-force / Spraying:** Her başarısız web girişinde **HTTP 401** kaydı oluşur; aynı IP'den veya kritik hesaplara karşı çok sayıda başarısız deneme brute-force işaretidir. Spraying tek parolayla çok hesapta düşük sayıda başarısızlık ürettiğinden, hesap bazında değil **domain genelinde** başarısız giriş trendini izlemek gerekir. Account lockout dalgalarını alarma bağla.

**SMB saldırıları:** Anormal yüksek SMB trafiği (özellikle mesai dışı), beklenmedik SMB komutları (aşırı write, olağandışı share erişimi), aynı IP'den çok sayıda başarısız SMB girişi, bilinen zafiyet sömürü imzaları ve olağandışı dosya/share erişim desenleri.

**Kerberos:** **Event ID 4769** (service ticket requested); tek hesaptan kısa sürede çok sayıda 4769, özellikle **RC4 (0x17)** tipiyle → Kerberoasting işareti. **Honeypot / canary SPN:** kimsenin kullanmadığı sahte servis hesabına gelen bilet talebi neredeyse kesin kötü niyetlidir.

**LLMNR / NTLM:** LLMNR/NBT-NS broadcast'lerine gelen beklenmedik yanıtları ve olağandışı NTLM doğrulama akışlarını izle.

---

## Savunma

**Parola politikası ve hijyen:** 8-12+ karakter, büyük/küçük harf + rakam + sembol; sözlükte bulunan ve varsayılan parolaları yasakla; değişimde aynı parolanın tekrarını engelle; yüksek yetkili hesapları yeniden adlandır; parola yöneticisi kullan; passphrase eğitimi ver.

**Saklama ve şifreleme:** Parolaları **bcrypt, Argon2 veya PBKDF2** ile sakla. **Password salting** (hash öncesi rastgele dize) aynı parolaya farklı hash ürettirir ve **rainbow table / pre-computed** saldırıları etkisiz kılar. **SYSKEY**'i güçlü parolayla etkinleştirip SAM'i şifrele; uygulamalar parolayı bellekte/diskte cleartext tutmasın.

**Protokol sertleştirme:** Cleartext/zayıf protokolleri kullanma; ağı etkilemeyeceğinden emin olarak **LM ve NTLM kimlik doğrulamasını devre dışı bırak**; **LLMNR ve NBT-NS'i kapat** (LLMNR Local Group Policy Editor'dan, NBT-NS TCP/IP ayarlarından) — poisoning zincirini kökten keser.

**Erişim / oturum kontrolleri:** **Account lockout** (deneme sayısı, sayaç, kilit süresi) ve **geo-lock**; ekranda parola maskeleme (shoulder-surfing); IDS/IPS ile şüpheli girişleri gerçek zamanlı engelleme; sistemleri güncel tutma.

**Kerberos'a özel:** Servis hesaplarına **25+ karakter rastgele parola**, mümkünse **gMSA** (otomatik yönetilen, ~120 karakter, periyodik değişen) — bilet kırma saldırılarına karşı en güçlü önlem. **RC4'ü kapatıp AES zorla**; least privilege uygula; pre-authentication'ı her hesapta açık tut (AS-REP Roasting'i engeller).

---

## Önemli Noktalar

- **Rainbow table yalnızca tuzsuz hash'lerde işe yarar; salting tam da bunu bozar** — ikisini birlikte hatırla.
- **Account lockout**, spraying ve brute-force'un ortak panzehiridir; spraying lockout'tan kaçmak için tasarlandığından domain geneli başarısız-giriş analizi şarttır.
- **gMSA + güçlü servis hesabı parolası** = Kerberos bilet kırma saldırılarına karşı en etkili savunma.
- **LLMNR/NBT-NS'i kapatmak**, poisoning ve ardışık NTLM relay / offline kırma zincirini tek hamlede keser.
- Brute-force tespitinin klasik göstergesi: web loglarında **HTTP 401** yığılması.
- **AS-REP (TGT, pre-auth kapalı)** · **Kerberoasting (TGS, SPN servis hesabı)** · **Pass-the-Ticket (bileti yeniden kullan)**.
