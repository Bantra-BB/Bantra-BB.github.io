# LDAP Enumeration Nedir

LDAP (Lightweight Directory Access Protocol), bir dizin servisine (directory service) erişmek ve sorgu yapmak için kullanılan protokoldür. Dizin servisi, ağdaki kullanıcıları, grupları, bilgisayarları ve kaynakları hiyerarşik bir ağaç yapısında tutan merkezi bir veritabanıdır. En bilinen örneği **Microsoft Active Directory**'dir; AD'nin omurgası LDAP'tir.

LDAP enumeration, bu dizini sorgulayarak kurumun iç yapısını çıkarmaktır. Saldırgan bu yolla şunları elde edebilir:

- **Kullanıcı hesapları** ve nitelikleri (ad, e-posta, telefon, departman, `description` alanında bazen parola)
- **Gruplar** ve üyelikleri (özellikle `Domain Admins`, `Enterprise Admins`)
- **Bilgisayar hesapları** ve servis hesapları (SPN'li hesaplar → Kerberoasting)
- **Organizational Unit (OU)** yapısı ve organizasyon şeması
- **Parola politikası** ve hesap kilitleme ayarları

Bu bilgiler, AD'ye yönelik sonraki saldırıların (password spraying, Kerberoasting, AS-REP roasting, yanal hareket) temelini oluşturur.

---

## Portlar

| Port | Protokol | Servis |
|------|----------|--------|
| **389** | TCP/UDP | LDAP (şifresiz veya StartTLS) |
| **636** | TCP | LDAPS (LDAP over SSL/TLS) |
| **3268** | TCP | Global Catalog (forest geneli sorgu) |
| **3269** | TCP | Global Catalog over SSL |

**Global Catalog** (3268), forest'taki tüm domain'lerin nesnelerinin bir alt kümesini tutar; tek bir domain controller'dan tüm forest'ı sorgulamayı sağlar. Bu yüzden geniş enumeration'da 3268 çok kullanışlıdır.

---

## LDAP dizin yapısı ve terimler

LDAP ağacı, DNS'e benzer şekilde tersten okunan bir yol ile adreslenir. Her nesnenin bir **Distinguished Name (DN)**'i vardır:

```
CN=Ahmet Yilmaz,OU=IT,OU=Calisanlar,DC=sirket,DC=local
```

| Kısaltma | Açılımı | Anlamı |
|----------|---------|--------|
| **DN** | Distinguished Name | Nesnenin ağaçtaki tam, benzersiz yolu |
| **CN** | Common Name | Nesnenin adı (kullanıcı, grup) |
| **OU** | Organizational Unit | Konteyner/klasör (departman gibi) |
| **DC** | Domain Component | Domain adının parçaları (`sirket.local` → `DC=sirket,DC=local`) |
| **RDN** | Relative Distinguished Name | DN'in en soldaki tek parçası (`CN=Ahmet Yilmaz`) |

**Base DN**, sorgunun başlayacağı kök noktadır (örn. `DC=sirket,DC=local`). Enumeration yaparken genelde önce base DN öğrenilir, sonra ağaç buradan taranır.

---

## rootDSE ve anonymous bind

Bir LDAP sunucusuna sorgu yapmadan önce kimlik doğrulanır; buna **bind** denir. İki önemli durum:

- **Anonymous bind:** Kullanıcı adı/parola olmadan bağlanma. Yanlış yapılandırılmış sunucularda hâlâ mümkündür ve kullanıcı/grup bilgilerini okutabilir.
- **Authenticated bind:** Geçerli bir domain kullanıcısıyla bağlanma. Düşük yetkili bir kullanıcı bile AD'de çok sayıda nesneyi okuyabildiği için, tek bir ele geçirilmiş hesap kapsamlı enumeration'a yeter.

**rootDSE** (root DSA-Specific Entry), sunucunun kimlik doğrulamadan önce bile verdiği özel bir giriştir. İçinde naming context'ler (base DN'ler), desteklenen LDAP sürümleri ve forest/domain fonksiyonel seviyeleri bulunur. Enumeration'ın ilk adımı genelde rootDSE'yi okuyup `defaultNamingContext` değerini (base DN) öğrenmektir.

> **Not:** Modern AD'de tam anonim erişim varsayılan olarak kısıtlıdır; rootDSE okunabilir ama kullanıcı listesi genelde authenticated bind ister. Yine de yanlış yapılandırmalar ve eski ortamlar nedeniyle anonymous bind her zaman denenir.

---

## Saldırı akışı

1. Scanning ile **389/636/3268** açık hostları (domain controller'ları) bul.
2. rootDSE'yi oku, `defaultNamingContext`'ten base DN'i çıkar.
3. Anonymous bind dene; olmuyorsa ele geçirilmiş bir domain hesabıyla authenticated bind yap.
4. Kullanıcıları, grupları, bilgisayarları ve OU yapısını sorgula.
5. Kritik nesneleri ayıkla: `Domain Admins` üyeleri, SPN'li servis hesapları, `description` alanında parola barındıran hesaplar, parolası hiç süresi dolmayan hesaplar.
6. Çıkanları sonraki AD saldırıları için kaydet.

---

## Özet

- LDAP, dizin servisine (çoğunlukla **Active Directory**) sorgu protokolüdür. Portlar: **389**, **636** (SSL), **3268/3269** (Global Catalog).
- Nesneler **DN** ile adreslenir: `CN`, `OU`, `DC` bileşenlerinden oluşur. Sorgu **base DN**'den başlar.
- **rootDSE** kimlik doğrulamadan okunabilir ve base DN'i verir. **Anonymous bind** her zaman denenir; olmazsa tek bir domain hesabı bile kapsamlı enumeration'a yeter.
- Çıktı (kullanıcılar, gruplar, SPN'li hesaplar, parola politikası) AD saldırılarının girdisidir.

---

Devamı:
- [LDAP Araçları ve Komutları](01-Araclar-ve-Komutlar.md)
- [Tespit ve Savunma](02-Tespit-ve-Savunma.md)
