# Enumeration Teknikleri

CEH, enumeration'ı protokollere göre ayırmadan önce genel teknikleri altı başlıkta toplar. Bu teknikler belirli bir araca bağlı değildir; her biri "hedeften bilgi koparmanın" farklı bir yoludur ve ilerleyen konularda protokol bazında tekrar karşına çıkar.

---

## 1. E-posta adreslerinden kullanıcı adı çıkarma

Kurumların e-posta adresleri çoğu zaman `kullaniciadi@domain.com` formatındadır ve `@` işaretinden önceki kısım genellikle Active Directory kullanıcı adıyla aynıdır.

```
ad.soyad@sirket.com      →  kullanıcı adı: ad.soyad
asoyad@sirket.com        →  kullanıcı adı: asoyad
```

Footprinting aşamasında web sitesinden, LinkedIn'den veya sızıntılardan toplanan birkaç e-posta adresi, kurumun **kullanıcı adı formatını** ortaya çıkarır. Format bilinince çalışan isim listesinden toplu kullanıcı adı listesi üretilebilir.

---

## 2. Default parolalarla bilgi çıkarma

Router, switch, yazıcı, IP kamera, IoT cihazları ve bazı yazılımlar varsayılan kullanıcı adı/parola ile gelir (`admin/admin`, `admin/password`, `cisco/cisco` gibi). Yönetici bunları değiştirmediyse saldırgan cihaza doğrudan giriş yapıp yapılandırma, kullanıcı ve ağ bilgilerini okuyabilir.

Default parola listeleri üreticilerin dokümanlarında ve bu iş için hazırlanmış açık veritabanlarında bulunur. SNMP'deki `public` / `private` community string'leri de bu tekniğin bir örneğidir.

---

## 3. Active Directory'ye brute force

Saldırgan, elindeki kullanıcı adı listesiyle domain'e karşı parola denemesi yapar. Amaç geçerli bir kullanıcı/parola çifti bulup domain'e kimliği doğrulanmış bir kullanıcı olarak erişmektir. Domain kullanıcısı olarak AD'den LDAP ile çok daha fazla bilgi çekilebilir.

> **Dikkat:** Klasik brute force (tek hesaba çok parola) hesap kilitleme politikasına takılır ve kullanıcıları kilitler. Bu yüzden pratikte **password spraying** (çok hesaba tek bir yaygın parola) tercih edilir. Test öncesinde domain'in lockout eşiği mutlaka öğrenilmelidir.

---

## 4. DNS zone transfer ile bilgi çıkarma

Zone transfer, birincil DNS sunucusundaki kayıtların ikincil sunucuya kopyalanması işlemidir. Sunucu bu isteği **sadece yetkili ikincil sunuculara** izin verecek şekilde kısıtlamadıysa, herhangi biri zone'daki tüm kayıtları çekebilir:

```bash
dig axfr @ns1.hedef.com hedef.com
```

Sonuç: tüm hostname'ler, iç IP adresleri, mail sunucuları ve servis kayıtları. Bu, ağın neredeyse tam bir haritasıdır. Detayı DNS enumeration konusunda.

---

## 5. Windows'tan kullanıcı gruplarını çıkarma

Windows sistemlerde NetBIOS/SMB üzerinden, özellikle **null session** (kullanıcı adı ve parola olmadan açılan anonim oturum) mümkünse, kullanıcılar ve gruplar listelenebilir. Hangi kullanıcının `Administrators` veya `Domain Admins` grubunda olduğunu bilmek, saldırganın hedef seçmesini sağlar.

```
net user /domain
net group "Domain Admins" /domain
```

Bu komutlar domain'e bağlı bir makinede, domain kullanıcısıyla çalıştırıldığında grup üyeliklerini verir. Detayı NetBIOS ve SMB enumeration konularında.

---

## 6. SNMP ile kullanıcı adı çıkarma

SNMP açık ve community string tahmin edilebilir ise, Windows sistemlerde SNMP üzerinden **yerel kullanıcı hesapları**, çalışan süreçler, kurulu yazılımlar ve açık portlar okunabilir. Kullanıcı listesi şu OID altında tutulur:

```bash
snmpwalk -v2c -c public 10.10.10.10 1.3.6.1.4.1.77.1.2.25
```

Detayı SNMP enumeration konusunda.

---

## Teknikler hangi konuda işleniyor?

| Teknik | İlgili konu |
|--------|-------------|
| E-postadan kullanıcı adı | Footprinting, SMTP enumeration |
| Default parolalar | SNMP enumeration, genel servis enumeration |
| AD brute force | LDAP enumeration, System Hacking |
| DNS zone transfer | DNS enumeration |
| Windows grupları | NetBIOS ve SMB enumeration |
| SNMP ile kullanıcı adı | SNMP enumeration |

---

## Özet

- CEH'in altı genel enumeration tekniği: **e-postadan kullanıcı adı, default parolalar, AD brute force, DNS zone transfer, Windows grupları, SNMP ile kullanıcı adı**.
- Hepsinin ortak amacı **geçerli kullanıcı adlarına** ve **iç ağ yapısına** ulaşmaktır.
- Brute force hesap kilitlemeye yol açar; lockout politikası öğrenilmeden denenmemelidir.

---

Devamı:
- [Enumeration Nedir](00-Nedir.md)
- [Servisler ve Portlar](02-Servisler-ve-Portlar.md)
