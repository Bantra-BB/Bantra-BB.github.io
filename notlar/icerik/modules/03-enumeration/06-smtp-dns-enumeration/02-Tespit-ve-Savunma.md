# SMTP ve DNS Enumeration — Tespit ve Savunma

SMTP ve DNS, internete açık olması gereken servislerdir; bu yüzden tamamen gizlenemezler. Savunma, sızan bilgiyi en aza indirmek üzerine kuruludur: SMTP'de kullanıcı doğrulama komutlarını kapatmak, DNS'te zone transfer'i kısıtlamak ve her ikisinde de anormal sorgu desenlerini izlemek.

---

## SMTP tarafı

**Tespit:**
- Tek kaynaktan kısa sürede çok sayıda **VRFY/EXPN/RCPT TO** komutu → kullanıcı enumeration.
- Çok sayıda `550 User unknown` cevabı üreten ardışık denemeler.
- Mail sunucusu loglarında (Postfix/Exchange) tek IP'den yoğun başarısız alıcı denemeleri.

**Savunma:**
- **VRFY ve EXPN komutlarını kapat.** Postfix'te `disable_vrfy_command = yes`. Modern mail sunucuları bunu varsayılan kapalı tutar.
- Geçerli ve geçersiz alıcıya **aynı** cevabı ver; `550` ve `250` farkını enumeration'a kapat (örn. tüm alıcıları kabul edip sonra reddetme yerine tutarlı davran).
- **Rate limiting / tarpit:** tek IP'den gelen aşırı RCPT denemelerini yavaşlat veya engelle (Postfix `smtpd_error_sleep_time`, `anvil`).
- Banner'ı sadeleştir; sürüm bilgisini açıkça yazma.
- Açık relay'i kapat (`smtp-open-relay` testinden temiz geç).
- SMTP'yi mümkünse yalnızca kimlik doğrulamalı submission (587 + STARTTLS) üzerinden kullanıcıya aç.

---

## DNS tarafı

**Tespit:**
- Yetkisiz bir IP'den gelen **AXFR (zone transfer)** isteği — çok belirgin bir iz, tek başına alarm sebebidir.
- Tek kaynaktan çok sayıda ardışık subdomain sorgusu → brute force.
- `+norecurse` ile gelen tekil sorgular → cache snooping.
- DNS sunucusu loglarında (query logging) olağandışı AXFR/IXFR girişleri.

**Savunma:**
- **Zone transfer'i kısıtla:** yalnızca yetkili ikincil name sunucularına izin ver.
  - BIND: `allow-transfer { 10.10.10.2; };` (gerisine kapalı) ve `allow-transfer { none; };` varsayılan.
  - Windows DNS: zone özelliklerinde "Only to servers listed on the Name Servers tab".
- Zone transfer'i mümkünse **TSIG** (paylaşımlı anahtarla imzalı) ile koru; IP tabanlı kısıtlamanın ötesine geç.
- **Split-horizon (split DNS):** iç kayıtları (iç IP'ler, iç hostname'ler) dış DNS'te hiç yayınlama. Dış dünya yalnızca dışa dönük kayıtları görsün.
- DNSSEC kullanıyorsan **NSEC yerine NSEC3** (opt-out) seç; zone walking'i zorlaştır.
- Resolver'da **cache snooping'e karşı** dışarıdan gelen `norecurse` sorgularını veya recursion'ı yetkisiz istemcilere kapat (`allow-recursion` yalnızca iç ağ).
- **53/TCP**'yi yalnızca gerçekten gereken (zone transfer yapan) host'lara aç.
- DNS query logging + SIEM ile AXFR ve yoğun subdomain sorgularına alarm koy.

---

## Özet

| | SMTP | DNS |
|---|------|-----|
| Port | 25 | 53 (TCP zone transfer) |
| Ana sızıntı | VRFY/EXPN/RCPT ile kullanıcı doğrulama | AXFR zone transfer, zone walking |
| Ana önlem | VRFY/EXPN kapat, cevapları eşitle, rate limit | `allow-transfer` kısıtla + TSIG, split DNS |
| İzleme | Yoğun RCPT/550 desenleri | Yetkisiz AXFR istekleri (tek başına alarm) |

- SMTP'de **VRFY/EXPN'i kapat**, geçerli/geçersiz cevabı aynılaştır, rate limit uygula.
- DNS'te **zone transfer'i yetkili sunuculara kısıtla** (ideali TSIG), iç kayıtları **split DNS** ile dışarı açma.
- Her ikisinde de anormal sorgu desenlerini SIEM'de izle; yetkisiz AXFR tek başına alarmdır.

---

Devamı:
- [SMTP Enumeration](00-SMTP-Enumeration.md)
- [DNS Enumeration](01-DNS-Enumeration.md)
