# Pass-the-Hash & Internal Monologue

Her iki saldırı da parolayı tahmin etmez; kimlik bilgisini (hash'i veya doğrulama yanıtını) ele geçirip kullanır. Ortak zemin, Windows'un kimlik doğrulamada parolanın kendisi yerine **hash**'i kullanmasıdır.

> **Temel kavramlar (kısa):**
> - **NTLM:** Windows'un challenge–response mantığıyla çalışan kimlik doğrulama protokolü; parola yerine parolanın hash'i üzerinden doğrulama yapar.
> - **Hash vs NetNTLM:** *NTLM hash*, parolanın SAM/AD'de saklanan türevidir. *NetNTLM (NTLMv1/v2) yanıtı* ise ağ doğrulaması sırasında bu hash'le üretilen challenge–response cevabıdır — hash'in kendisi değil, ondan türeyen yanıttır.
> - **SAM (Security Accounts Manager):** Yerel kullanıcı hesaplarının parola hash'lerini tutan Windows veritabanı.
> - **LSASS (Local Security Authority Subsystem Service):** Oturum açmış kullanıcıların kimlik bilgilerini (parola, hash, Kerberos bileti) bellekte tutan Windows process'i; credential hırsızlığının birincil hedefidir.
> - **SSPI (Security Support Provider Interface):** Uygulamaların NTLM/Kerberos gibi kimlik doğrulama sağlayıcılarıyla konuşmasını sağlayan Windows arayüzü.

---

## Pass-the-Hash (PtH)

PtH saldırısı, saldırganın ele geçirdiği bir hash'i **yerel (local) oturuma enjekte edip**, ağ kaynaklarında kimlik doğrulamak için kullanmasıdır. Mantığı: saldırgan oturum açmış bir **domain admin hesabının hash'ini** bulup çıkarır ve bununla **domain controller'a** giriş yapar.

### Neden mümkün?

Kimlik doğrulamada **hash kullanan** sistemlerde çalışır. Saldırgan önce hedef sunucuyu sömürüp **SAM** veritabanından hash'leri alır, sonra bu hash'leri doğrudan kimlik doğrulamada kullanır. **NTLM veya LM kullanan her sistem** (Windows, UNIX veya başka OS) açıktır; **Windows, SSO (Single Sign-On) özelliği yüzünden daha savunmasızdır**, çünkü SSO parolaları sistemde saklar. Oturum açmış hash'ler **SAM**'de tutulur ve **`lsass.exe`** process'inden elde edilebilir.

### Hash elde etme teknikleri

- Admin yetkisi ele geçirip yerel kullanıcı veritabanından parola hash'lerinin **cache** değerlerini yakalamak (ağ yöneticisi offline kullanımını kısıtlayabileceği için her zaman uygulanabilir olmayabilir).
- Yerel **SAM**'den parola hash'lerini dump edip yerel kullanıcıların hash'lerini almak ve admin hesaplarına erişerek diğer bağlı sistemleri ele geçirmek.
- İstemci–sunucu arasındaki **LM/NTLM challenge–response** mesajlarını yakalayıp brute-force ile hash'leri çıkarmak.
- Yerel kullanıcıların ve güvenlik domaininin credential bilgilerini **`lsass.exe`** process'inden almak.

### Saldırının adımları

1. Yerel/uzak bir exploit ile bir **workstation veya sunucu** ele geçirilir.
2. **Mimikatz** gibi araçlarla hash'ler çıkarılır ve bir **domain admin hesabı hash'i** bulunur.
3. Elde edilen hash yerel **`lsass.exe`** process'ine yerleştirilir ve bu hash'le **herhangi bir sisteme (domain controller dahil)** aynı kimlikle giriş yapılır.
4. **AD veritabanından** tüm hash'ler elde edilir.
5. Artık domaindeki **herhangi bir hesap ele geçirilebilir**.

> **Kilit nokta:** PtH'de hash **kırılmaz**; hash doğrudan parola yerine geçer. Tek bir domain admin hash'i tüm domaini ele geçirmeye yeter.

---

## Internal Monologue Attack

PtH'e benzer ama kritik bir farkı vardır: **LSASS process'inin bellek alanını dump etmez**. Bu sayede **Windows Credential Guard ve antivirüsü atlatır**. Bu yüzden genellikle **Mimikatz'in çalıştırılamadığı güvenli ortamlarda** tercih edilir.

**Çalışma mantığı:** Bir user-mode uygulamadan **SSPI** kullanılarak NTLM kimlik doğrulama paketine **yerel bir prosedür çağrısı (local procedure call)** yapılır ve **oturum açmış kullanıcının bağlamında NetNTLM yanıtı** hesaplatılır. Yani hash'i bellekten çekmek yerine, sisteme **kendi kendine bir NTLM yanıtı ürettirir**.

### Saldırının adımları

1. **NetNTLMv1 güvenlik kontrolleri devre dışı bırakılır** (`LMCompatibilityLevel`, `NTLMMinClientSec`, `RestrictSendingNTLMTraffic` değerleri değiştirilerek) — böylece zayıf, kolay kırılabilen yanıt zorlanır.
2. Aktif process'lerden **non-network logon token'ları** çıkarılıp meşru kullanıcılar gibi görünülür (masquerade).
3. Her taklit edilen kullanıcı için **NTLM SSP ile yerel etkileşip**, o kullanıcının güvenlik bağlamında seçilen challenge'a karşı **NetNTLMv1 yanıtı** alınır.
4. Değiştirilen **NetNTLMv1 ayarları eski haline** getirilir.
5. Yakalanan yanıtın **NTLM hash'i rainbow table** yöntemiyle kırılır.
6. Kırılan hash ile **sistem seviyesinde erişim** elde edilir.

> **Kilit nokta:** Internal monologue, NetNTLMv1'i geçici olarak **zayıflatıp (downgrade)** güvenli bir yanıt ürettirir, sonra ayarları geri alır. LSASS'a hiç dokunmadığı için Credential Guard/AV tetiklenmez.

---

## Karşılaştırma

| | Pass-the-Hash | Internal Monologue |
|---|---|---|
| Hash/yanıt kaynağı | **SAM** / `lsass.exe` dump | **SSPI** ile yerel NetNTLM yanıtı (LSASS dump **yok**) |
| Kırma gerekir mi? | Hayır, hash doğrudan kullanılır | Evet, NetNTLM yanıtı **rainbow table** ile kırılır |
| Öne çıkan avantaj | Tek domain admin hash'i → tüm domain | **Credential Guard / AV atlatma** |
| Tipik araç | Mimikatz | (Mimikatz'siz) SSPI tabanlı |

## Savunma (ortak)

- **LSASS korumaları:** Credential Guard ve Protected Process Light (PPL) ile LSASS belleğine erişimi kısıtla.
- **LAPS** ile yerel admin parolalarını makine başına benzersiz kıl — bir hash'in tüm ağda işe yaramasını önler.
- **NTLM/LM'i azalt veya kapat**, mümkünse Kerberos'a geç; eski/zayıf NTLMv1'i engelle.
- **Least privilege** ve tiered-admin modeliyle domain admin oturumlarını sınırla.
- LSASS'a erişen süreçleri ve anormal SMB/WMI oturumlarını izle (aynı hash'in çok sayıda makinede kullanımı PtH işaretidir).
