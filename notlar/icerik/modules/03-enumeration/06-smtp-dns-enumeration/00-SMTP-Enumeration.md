# SMTP Enumeration

SMTP (Simple Mail Transfer Protocol), e-posta gönderiminden sorumlu protokoldür. Mail sunucuları, bir adrese posta kabul edip etmeyeceğine karar verirken alıcının geçerli olup olmadığını kontrol eder. SMTP enumeration, bu kontrol davranışını kullanarak sunucudaki **geçerli kullanıcı adlarını** tespit etmektir.

Elde edilebilecekler:

- Sunucuda **geçerli kullanıcı/e-posta hesapları**
- Mail sunucusu yazılımı ve sürümü (banner)
- İç kullanıcı adı formatı (sonraki parola saldırıları için)

---

## Port

| Port | Protokol | Servis |
|------|----------|--------|
| **25** | TCP | SMTP |
| **587** | TCP | SMTP (submission, STARTTLS) |
| **465** | TCP | SMTPS (SSL) |

---

## Üç temel komut

SMTP enumeration üç SMTP komutunun cevaplarına dayanır:

| Komut | Amacı | Davranış |
|-------|-------|----------|
| **VRFY** | Bir kullanıcının var olup olmadığını doğrular | Varsa `250`, yoksa `550` döner |
| **EXPN** | Bir dağıtım listesinin/alias'ın üyelerini açar | Üyeleri listeler |
| **RCPT TO** | Alıcıyı belirtir | Geçerli alıcıya `250`, geçersize `550` döner |

Mantık şudur: sunucu geçerli ve geçersiz kullanıcıya **farklı cevap** veriyorsa, bu fark kullanıcı adını doğrular.

**Telnet/netcat ile manuel:**

```bash
nc -nv 10.10.10.10 25
# bağlanınca:
HELO test
VRFY root
VRFY admin
VRFY gecersizkullanici
```

Örnek cevaplar:

```
252 2.0.0 root            ← var (veya kontrol edilemiyor)
550 5.1.1 User unknown    ← yok
```

**RCPT TO yöntemi** (VRFY kapalıysa):

```
HELO test
MAIL FROM:<test@test.com>
RCPT TO:<admin@hedef.com>      → 250 = geçerli
RCPT TO:<yok@hedef.com>        → 550 = geçersiz
```

---

## Araçlar

**smtp-user-enum** — kelime listesiyle toplu kullanıcı doğrulama:

```bash
smtp-user-enum -M VRFY -U users.txt -t 10.10.10.10
smtp-user-enum -M RCPT -U users.txt -t 10.10.10.10
smtp-user-enum -M EXPN -U users.txt -t 10.10.10.10
```

`-M` yöntem (VRFY/EXPN/RCPT), `-U` kullanıcı listesi, `-t` hedef.

**Nmap NSE:**

```bash
nmap -p 25 --script smtp-commands 10.10.10.10        # sunucunun desteklediği komutlar + banner
nmap -p 25 --script smtp-enum-users 10.10.10.10      # VRFY/EXPN/RCPT ile kullanıcı enumeration
nmap -p 25 --script smtp-open-relay 10.10.10.10      # açık relay kontrolü
```

**Metasploit:**

```bash
msf6 > use auxiliary/scanner/smtp/smtp_enum
msf6 > set RHOSTS 10.10.10.10
msf6 > set USER_FILE users.txt
msf6 > run
```

Banner grabbing (sürüm tespiti):

```bash
nc -nv 10.10.10.10 25        # bağlanınca ilk satır banner'dır (örn. "220 mail.hedef.com ESMTP Postfix")
```

---

## Özet

- SMTP **25/TCP**'de çalışır; enumeration **VRFY**, **EXPN**, **RCPT TO** komutlarının geçerli/geçersiz kullanıcıya verdiği **farklı cevaba** dayanır.
- VRFY kullanıcı doğrular, EXPN listeyi açar, RCPT TO alıcıyı sınar. `250` = var, `550` = yok.
- Araçlar: **smtp-user-enum** (`-M VRFY/EXPN/RCPT`), Nmap `smtp-enum-users`/`smtp-commands`, Metasploit `smtp_enum`.
- Banner, mail sunucusu türünü ve sürümünü ele verir.

---

Devamı:
- [DNS Enumeration](01-DNS-Enumeration.md)
- [Tespit ve Savunma](02-Tespit-ve-Savunma.md)
