# DNS Enumeration

DNS (Domain Name System), alan adlarını IP adreslerine çeviren servistir. DNS sunucuları, bir domain hakkında çok sayıda kayıt tutar; bu kayıtlar yanlış yapılandırma nedeniyle dışarı sızarsa, saldırgan kurumun **ağ haritasını** büyük ölçüde çıkarabilir. DNS enumeration, footprinting aşamasıyla da örtüşür ama enumeration'da asıl hedef **zone transfer** ile tüm kayıtları toplu çekmektir.

Elde edilebilecekler:

- Hostname'ler ve bunlara karşılık gelen **iç IP adresleri**
- Mail sunucuları (MX), name sunucuları (NS)
- Alt alan adları (subdomains)
- Servis kayıtları (SRV) — AD ortamında domain controller'lar burada görünür

---

## Port ve kayıt türleri

| Port | Protokol | Kullanım |
|------|----------|----------|
| **53** | UDP | Normal DNS sorguları |
| **53** | TCP | **Zone transfer** ve büyük cevaplar |

| Kayıt | Anlamı |
|-------|--------|
| **A / AAAA** | Hostname → IPv4 / IPv6 |
| **NS** | Domain'in name sunucuları |
| **MX** | Mail sunucuları |
| **CNAME** | Takma ad (alias) |
| **SOA** | Zone'un yetkili başlangıç kaydı |
| **PTR** | IP → hostname (reverse DNS) |
| **TXT** | Serbest metin (SPF, DKIM, doğrulama kayıtları) |
| **SRV** | Servis konumu (AD'de `_ldap`, `_kerberos` → DC'ler) |

---

## Zone transfer (AXFR)

Zone transfer, birincil DNS sunucusundaki tüm zone kayıtlarının ikincil sunucuya kopyalanmasıdır. Sunucu bu isteği **yalnızca yetkili ikincil sunuculara** vermek üzere kısıtlamadıysa, herkes tüm zone'u çekebilir. Bu, DNS enumeration'ın en değerli bulgusudur.

```bash
dig axfr @ns1.hedef.com hedef.com         # dig ile zone transfer
host -l hedef.com ns1.hedef.com           # host ile
nslookup                                   # interaktif
  > server ns1.hedef.com
  > set type=any
  > ls -d hedef.com
```

`dig axfr` başarılı olursa tüm A, MX, NS, CNAME, SRV kayıtları tek seferde listelenir — ağın neredeyse tam haritası. Başarısız olursa `Transfer failed` veya boş cevap döner (sunucu doğru yapılandırılmış demektir).

Hangi name sunucularına deneneceğini bulmak için:

```bash
dig ns hedef.com +short                   # name sunucularını listele, sonra her birine AXFR dene
```

---

## DNSSEC zone walking

DNSSEC, DNS kayıtlarını imzalayarak sahteciliği önler. Ancak **NSEC** kayıtları, bir domain'de "var olan bir sonraki kaydı" zincirleme gösterdiği için, saldırgan bu zinciri takip ederek **tüm alt alan adlarını** sıralı şekilde çıkarabilir. Buna **zone walking** denir.

```bash
ldns-walk hedef.com                        # NSEC zincirini yürü
nsec3walker ...                            # NSEC3 (hash'li) için
```

NSEC3, isimleri hash'leyerek walking'i zorlaştırır ama çevrimdışı hash kırma ile kısmen yine aşılabilir. En iyi önlem, NSEC3'ü `opt-out` ve agresif parametrelerle kullanmak veya white-lies tekniğidir.

---

## DNS cache snooping

DNS cache snooping, bir DNS çözümleyicinin (resolver) önbelleğinde belirli bir alan adının olup olmadığını sorarak, o ağdaki kullanıcıların **hangi siteleri ziyaret ettiğini** çıkarma tekniğidir:

```bash
dig @resolver.hedef.com ornek-site.com +norecurse
```

`+norecurse` ile resolver'ın yalnızca önbelleğine bakması istenir. Cevap hızlı ve dolu gelirse, o kayıt önbellektedir — yani biri yakın zamanda o siteyi sormuştur.

---

## Araçlar

| Araç | Özelliği |
|------|----------|
| **dig / host / nslookup** | Temel sorgular ve zone transfer |
| **dnsrecon** | Zone transfer, brute force, SRV, cache snooping — hepsi bir arada |
| **dnsenum** | Zone transfer + subdomain brute force + Google scraping |
| **fierce** | Subdomain keşfi ve zone transfer |
| **DNSdumpster / crt.sh** | Pasif subdomain keşfi (footprinting) |
| **Nmap** | `dns-zone-transfer`, `dns-srv-enum`, `dns-brute` |

```bash
dnsrecon -d hedef.com -t axfr             # zone transfer
dnsrecon -d hedef.com -t brt -D wordlist.txt   # subdomain brute force
dnsenum hedef.com
nmap --script dns-zone-transfer --script-args dns-zone-transfer.domain=hedef.com -p 53 ns1.hedef.com
```

---

## Özet

- DNS **53/UDP** (sorgu) ve **53/TCP** (zone transfer) üzerinde çalışır. Kayıt türleri: A, NS, MX, CNAME, SOA, PTR, TXT, **SRV** (AD'de DC'ler).
- **Zone transfer (AXFR)** kısıtlanmamışsa tüm zone çekilir: `dig axfr @ns hedef.com`. Enumeration'ın en değerli bulgusu.
- **DNSSEC zone walking** (NSEC) alt alan adlarını zincirleme ortaya çıkarır; **cache snooping** ziyaret edilen siteleri sızdırır.
- Araçlar: **dnsrecon**, **dnsenum**, **fierce**, Nmap `dns-*`.

---

Devamı:
- [SMTP Enumeration](00-SMTP-Enumeration.md)
- [Tespit ve Savunma](02-Tespit-ve-Savunma.md)
