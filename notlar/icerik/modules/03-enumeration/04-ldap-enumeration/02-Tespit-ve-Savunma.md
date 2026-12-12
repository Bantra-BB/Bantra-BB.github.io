# LDAP Enumeration — Tespit ve Savunma

LDAP, Active Directory'nin çalışması için gereklidir; kapatılamaz. Bu yüzden savunma, LDAP'i yok etmek değil, **anonim erişimi engellemek**, trafiği **şifrelemek**, sorguları **izlemek** ve dizinde **sızdırılacak hassas bilgi bırakmamaktır**.

---

## Tespit: enumeration'ın izleri

| Teknik | Tipik iz |
|--------|----------|
| Anonymous bind denemesi | Kimliksiz (null) bind istekleri, ardından geniş subtree sorguları |
| Toplu kullanıcı/grup çekme | Tek kaynaktan kısa sürede `objectClass=user`/`group` için geniş kapsamlı (`subtree`) sorgular |
| SPN taraması | `servicePrincipalName=*` filtresiyle sorgu (Kerberoasting hazırlığı) |
| ldapdomaindump/windapsearch | Tek oturumda tüm dizini kapsayan ardışık sorgu seli |

**Windows olay kayıtları:**

- **Directory Service** ve **Security** loglarında LDAP bind olayları.
- **Event 1644** (DC'de "LDAP search" tanılama logu açıksa): pahalı/verimsiz LDAP sorgularını gösterir; geniş subtree taramaları burada görünür.
- **Event 4662**: dizin nesnesi üzerinde yapılan işlemler (SACL denetimi açıksa).
- Çok sayıda **4625** (anonim veya tek hesapla başarısız bind denemesi) → LDAP brute force.

> **İpucu:** Microsoft'un **AD Audit** / gelişmiş denetim politikalarıyla "Directory Service Access" alt kategorisini açmak, dizin sorgularının kime/neye yöneldiğini görünür kılar. Modern tespitte **Microsoft Defender for Identity** (eski ATA) anormal LDAP enumeration'ı (örn. BloodHound/SharpHound desenlerini) doğrudan yakalar.

**Ağ tarafı:**
```
ldap                                     # Wireshark: tüm LDAP trafiği
ldap.protocolOp == 3                     # searchRequest paketleri
```
389/TCP'de (şifresiz) geçen sorgular Wireshark'ta okunabilir; bu hem tespit hem de LDAPS'e geçme gerekçesidir.

---

## Savunma önlemleri

**Anonim erişimi kapat:**
- AD'de anonim LDAP sorgularını engelle. `dsHeuristics` niteliğindeki 7. karakter anonim işlemleri kontrol eder; varsayılanda anonim bind kısıtlıdır, bu ayarın gevşetilmemiş olduğundan emin ol.
- `Pre-Windows 2000 Compatible Access` grubunu gözden geçir; bu grup geniş anonim/authenticated okuma izni verebilir.

**Trafiği şifrele:**
- **LDAPS (636)** veya **LDAP over StartTLS** kullan; şifresiz 389 üzerinden kimlik bilgisi ve sorgu gitmesini engelle.
- **LDAP channel binding** ve **LDAP signing**'i zorunlu kıl (Microsoft bunu sertleştirme olarak önerir); aradaki MITM ve relay saldırılarını zorlaştırır.

**En az yetki ve erişim kontrolü:**
- Normal kullanıcıların hassas niteliklere (örn. `ms-Mcs-AdmPwd` LAPS parolaları, servis hesabı detayları) erişimini ACL ile kısıtla.
- Dışarıya açık hiçbir sistemde LDAP portlarını internete açma; 389/636/3268/3269'u perimeter firewall'da kapat.

**Dizinde hassas veri bırakma:**
- Kullanıcı `description`, `info`, `comment` alanlarına **asla parola veya gizli bilgi yazma**. Enumeration'da ilk okunan yer burasıdır.
- Servis hesaplarına uzun, karmaşık parolalar ver ve mümkünse **gMSA (group Managed Service Accounts)** kullan; bu Kerberoasting'i pratikte etkisiz kılar.

**İzle:**
- Geniş subtree LDAP sorgularına ve `servicePrincipalName=*` filtrelerine SIEM alarmı koy.
- Defender for Identity / benzeri bir çözümle BloodHound tarzı toplu enumeration desenlerini yakala.

---

## Özet

- İzler: anonim/null bind, tek kaynaktan geniş `subtree` sorguları, `servicePrincipalName=*` filtreleri; DC'de Event 1644/4662, çok sayıda 4625.
- Anonim LDAP erişimini kapat, `Pre-Windows 2000 Compatible Access` grubunu denetle.
- **LDAPS/StartTLS** kullan, **LDAP signing + channel binding**'i zorunlu kıl.
- `description`/`info` alanlarına parola yazma; servis hesapları için **gMSA** tercih et.
- 389/636/3268/3269'u dışarı kapat; Defender for Identity ile toplu enumeration'ı tespit et.

---

Devamı:
- [LDAP Enumeration Nedir](00-Nedir.md)
- [LDAP Araçları ve Komutları](01-Araclar-ve-Komutlar.md)
