# Enumeration Nedir

Enumeration, hedef sistemlerle **aktif bağlantı kurup** onlara yönlendirilmiş sorgular göndererek detaylı bilgi çıkarma aşamasıdır. Scanning aşaması "hangi host ayakta, hangi port açık" sorularını cevaplar; enumeration ise açık bulunan servislerin içine girip **kullanıcı adlarını, grupları, paylaşımları, makine adlarını ve yapılandırma bilgilerini** listeler.

Kısaca: scanning kapıların yerini bulur, enumeration o kapıların arkasında kim olduğunu ve neyin saklandığını sorar.

---

## Scanning ile farkı

| | Scanning | Enumeration |
|---|---|---|
| Soru | Ne açık? | Açık olanın içinde ne var? |
| Bağlantı | Paket gönderip cevaba bakar, çoğu zaman bağlantı kurmaz | Servise gerçekten bağlanır ve sorgu yapar |
| Çıktı | IP, port, servis, sürüm, OS | Kullanıcılar, gruplar, paylaşımlar, politikalar, cihaz yapılandırması |
| İz | Loglara düşebilir | Kesin olarak loglara düşer (oturum, sorgu, kimlik doğrulama denemesi) |
| Ortam | İnternet veya iç ağ | Çoğunlukla **iç ağ (intranet)** |

Enumeration teknikleri genelde iç ağda uygulanır. NetBIOS, SMB, SNMP, LDAP gibi servisler normalde internete açık olmaz; açıksa bu zaten başlı başına bir bulgudur.

---

## Enumeration ile elde edilen bilgiler

CEH, enumeration sonunda toplanabilecek bilgileri şöyle listeler:

- **Ağ kaynakları** (network resources)
- **Ağ paylaşımları** (network shares): `C$`, `ADMIN$`, `IPC$` ve kullanıcıların açtığı klasörler
- **Routing tabloları**
- **Denetim (audit) ve servis ayarları**
- **SNMP ve FQDN bilgileri**
- **Makine adları**
- **Kullanıcılar ve gruplar**
- **Uygulamalar ve banner'lar**

Bu bilgilerin en değerlisi genellikle **kullanıcı adı listesidir**. Elinde geçerli kullanıcı adları olan saldırgan için parola tahmini, password spraying ve brute force saldırıları çok daha verimli hale gelir.

---

## Metodoloji içindeki yeri

```
Footprinting & Recon  →  Scanning  →  Enumeration  →  Vulnerability Analysis  →  System Hacking
   (pasif, temassız)     (aktif)      (aktif, derin)
```

Scanning'den gelen açık port listesi enumeration'ın girdisidir. Örneğin:

| Scanning çıktısı | Uygulanacak enumeration |
|------------------|-------------------------|
| `137/udp`, `139/tcp` açık | NetBIOS enumeration |
| `445/tcp` açık | SMB enumeration |
| `161/udp` açık | SNMP enumeration |
| `389/tcp` açık | LDAP enumeration |
| `25/tcp` açık | SMTP enumeration |
| `53/tcp` açık | DNS zone transfer denemesi |

Enumeration'dan çıkan kullanıcı, servis ve sürüm bilgileri de bir sonraki aşama olan vulnerability analysis'in ve system hacking'deki parola saldırılarının girdisi olur.

---

## Neden riskli bir aşamadır?

- Servise gerçekten bağlanıldığı için **oturum logları** oluşur (örn. Windows'ta anonim oturum açma kayıtları).
- Default parola ve brute force denemeleri **hesap kilitlenmesine** (account lockout) yol açabilir ve kullanıcıları etkiler.
- SNMP'de read-write community string ile yapılan bir hata cihaz yapılandırmasını değiştirebilir.

> **Not:** Enumeration doğrudan hedef sistemlerle etkileşim kurduğu için yalnızca **yazılı izin** alınmış bir test kapsamında yapılmalıdır. Kapsam dışı bir sisteme yapılan enumeration, saldırı girişimi olarak değerlendirilir.

---

## Özet

- Enumeration, hedefe **aktif bağlanıp** sorgu göndererek kullanıcı, grup, paylaşım, makine adı ve yapılandırma bilgisi çıkarmaktır.
- Scanning'den farkı: sadece neyin açık olduğuna bakmaz, açık servisin içini sorgular.
- Çoğunlukla **iç ağda** uygulanır ve kesin olarak iz bırakır.
- En değerli çıktısı geçerli **kullanıcı adı listesidir**; parola saldırılarının temelini oluşturur.

---

Devamı:
- [Enumeration Teknikleri](01-Enumeration-Teknikleri.md)
- [Servisler ve Portlar](02-Servisler-ve-Portlar.md)
