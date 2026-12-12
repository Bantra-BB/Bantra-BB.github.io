# LDAP Araçları ve Komutları

LDAP enumeration araçları iki gruba ayrılır: komut satırından ham LDAP sorgusu yapan araçlar (ldapsearch) ve dizini ağaç halinde gezmeyi sağlayan GUI tarayıcılar (AD Explorer). CEH lab'ında Windows tarafında **AD Explorer**, Linux tarafında **ldapsearch** ve **Nmap NSE** öne çıkar.

---

## ldapsearch (Linux)

`ldapsearch` (OpenLDAP istemcisi), komut satırından LDAP sorgusu yapmanın standart yoludur.

**Adım 1 — rootDSE'yi oku (base DN'i öğren):**

```bash
ldapsearch -x -H ldap://10.10.10.10 -s base namingContexts
```

`-x` basit kimlik doğrulama (anonymous), `-H` sunucu URI, `-s base` yalnızca kökü sorgula. Çıktıdaki `defaultNamingContext` veya `namingContexts` değeri base DN'i verir (örn. `DC=sirket,DC=local`).

**Adım 2 — anonymous bind ile tüm nesneleri çek:**

```bash
ldapsearch -x -H ldap://10.10.10.10 -b "DC=sirket,DC=local"
```

**Adım 3 — yalnızca kullanıcıları filtrele:**

```bash
ldapsearch -x -H ldap://10.10.10.10 -b "DC=sirket,DC=local" "(objectClass=person)" sAMAccountName description
```

**Authenticated bind (geçerli hesapla):**

```bash
ldapsearch -x -H ldap://10.10.10.10 -D "CN=user,CN=Users,DC=sirket,DC=local" -w 'Parola' -b "DC=sirket,DC=local" "(objectClass=user)"
```

`-D` bind DN (kiminle bağlanıldığı), `-w` parola. Parolayı komut satırına yazmak yerine `-W` ile interaktif sormasını sağlamak daha güvenlidir.

**İşe yarayan LDAP filtreleri:**

| Filtre | Ne bulur |
|--------|----------|
| `(objectClass=user)` | Tüm kullanıcı nesneleri |
| `(objectClass=group)` | Gruplar |
| `(objectClass=computer)` | Bilgisayar hesapları |
| `(servicePrincipalName=*)` | SPN'li hesaplar (Kerberoasting hedefleri) |
| `(userAccountControl:1.2.840.113556.1.4.803:=2)` | Devre dışı hesaplar |
| `(userAccountControl:1.2.840.113556.1.4.803:=65536)` | Parolası hiç süresi dolmayan hesaplar |
| `(adminCount=1)` | Yetkili (korumalı) hesaplar |

> **İpucu:** `description` ve `info` alanları sık sık yöneticiler tarafından not olarak kullanılır ve bazen düz metin parola barındırır. Enumeration'da bu alanlar mutlaka taranır.

---

## AD Explorer (Windows)

**AD Explorer** (Sysinternals), Active Directory'yi bir dosya gezgini gibi ağaç halinde gösteren GUI aracıdır. CEH lab'ındaki LDAP enumeration demonstrasyonu bununla yapılır.

Kullanım:
1. AD Explorer'ı aç, `Connect to` penceresinde domain controller IP'sini, kullanıcı adını ve parolayı gir (anonim için boş bırakılabilir).
2. Sol panelde ağaç açılır: `DC=sirket,DC=local` → `CN=Users`, `OU=...`.
3. Bir kullanıcıya tıklayınca tüm nitelikleri (attributes) sağ panelde listelenir.
4. `Search` ile belirli nesneleri (örn. tüm gruplar) filtreleyebilir, snapshot alıp çevrimdışı inceleyebilirsin.

---

## Nmap NSE

```bash
nmap -p 389 --script ldap-rootdse 10.10.10.10              # rootDSE / base DN
nmap -p 389 --script ldap-search 10.10.10.10 \
  --script-args 'ldap.base="dc=sirket,dc=local"'            # nesneleri çek
nmap -p 389 --script ldap-brute 10.10.10.10 \
  --script-args 'ldap.base="cn=users,dc=sirket,dc=local"'   # kullanıcı/parola denemesi
```

`ldap-rootdse` kimlik doğrulamadan base DN'i ve sunucu bilgisini verir; enumeration'a başlamak için en hızlı yoldur.

---

## Diğer araçlar

| Araç | Öne çıkan özelliği |
|------|-------------------|
| **windapsearch** | Python; kullanıcı, grup, Domain Admins, SPN'li hesapları hazır sorgularla çeker |
| **ldapdomaindump** | Authenticated bind ile tüm domain'i çekip HTML/JSON/CSV rapor üretir |
| **ldapenum** | Perl tabanlı; kullanıcı ve grup enumeration'ı |
| **nmap ldap-\*** | Yukarıdaki NSE scriptleri |
| **JXplorer** | Çok platformlu Java GUI LDAP tarayıcı |
| **Softerra LDAP Administrator** | Windows için gelişmiş ticari LDAP istemcisi |
| **ADExplorer** | Sysinternals GUI (yukarıda) |
| **Python `ldap3`** | Kendi enumeration scriptini yazmak için kütüphane |

Windows domain ortamında **PowerView** (`Get-DomainUser`, `Get-DomainGroup`) ve yerleşik `dsquery`/`Get-ADUser` komutları da LDAP üzerinden çalışır; bunlar System Hacking / AD saldırı aşamasında daha detaylı işlenir.

---

## Lab'da dene

RedOps'ta bir Windows Server'ı domain controller yap (AD DS rolü) ve birkaç test kullanıcısı/grubu oluştur. Kali'den:

1. `ldapsearch -x -H ldap://<DC> -s base namingContexts` → base DN'i al.
2. `ldapsearch -x -H ldap://<DC> -b "<baseDN>" "(objectClass=user)" sAMAccountName` → anonim kullanıcı listesi çıkıyor mu gör.
3. Çıkmıyorsa bir test hesabının bilgileriyle authenticated bind yapıp farkı gözlemle.
4. Bir test kullanıcısının `description` alanına parola yaz ve `ldapsearch` ile ne kadar kolay okunduğunu gör — bu, "AD'de not alanına parola yazma" riskini somutlaştırır.

---

## Özet

- **ldapsearch**: önce `-s base namingContexts` ile base DN, sonra `-b "<baseDN>"` ile nesneler. `-x` anonim, `-D`/`-w` authenticated bind.
- Kritik filtreler: `(objectClass=user)`, `(servicePrincipalName=*)`, `description` alanı.
- **AD Explorer** (Sysinternals) dizini GUI'de ağaç olarak gezer; CEH lab'ının aracı budur.
- **Nmap** `ldap-rootdse` base DN'i kimlik doğrulamadan verir; `windapsearch` ve `ldapdomaindump` hazır sorgular sunar.

---

Devamı:
- [LDAP Enumeration Nedir](00-Nedir.md)
- [Tespit ve Savunma](02-Tespit-ve-Savunma.md)
