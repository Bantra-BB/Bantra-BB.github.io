# Enumeration Countermeasures — Genel Önlemler

Her protokolün kendi tespit ve savunma notu var; bu not onların üzerine bir **özet ve sınav tekrar tablosu** niteliğindedir. Enumeration'a karşı savunma tek bir ayara indirgenemez, ama tüm protokollerde tekrar eden birkaç ilke vardır. CEH, countermeasures'ı protokol bazında ve genel ilkeler olarak ikiye ayırır.

---

## Ortak ilkeler

Enumeration'a karşı savunmanın tamamı dört ilkeye dayanır:

1. **Gereksiz servisi kapat.** Kullanılmayan her açık servis (NetBIOS, finger, TFTP, SNMP...) sadece saldırı yüzeyidir. En etkili önlem, ihtiyaç duyulmayanı tamamen devre dışı bırakmaktır.
2. **Anonim/varsayılan erişimi kaldır.** Null session, anonim bind, `public`/`private` community, anonim FTP — hepsi "kimlik doğrulamadan bilgi verme" hatasıdır. Varsayılanları değiştir, anonimi kapat.
3. **En az bilgiyi sızdır.** Banner'ları sadeleştir, `description` alanlarına parola yazma, iç kayıtları dışarı yayınlama (split DNS), hata/cevap farklarını eşitle (SMTP).
4. **İzle ve kısıtla.** Portları dış ağa kapat, erişimi yetkili host'larla sınırla, anormal sorgu desenlerini SIEM/IDS ile yakala.

---

## Protokol bazında özet tablo

| Servis | Port | En kritik hata | Ana önlem |
|--------|------|----------------|-----------|
| **NetBIOS/SMB** | 137-139, 445 | Null session, SMBv1, anonim SAM | NetBT kapat, SMBv1 kapat + signing, `RestrictAnonymous` |
| **SNMP** | 161/162 | `public`/`private`, v1/v2c düz metin | v3 authPriv, community değiştir, NMS'e kısıtla |
| **LDAP** | 389/636/3268 | Anonim bind, `description`'da parola | Anonim kapat, LDAPS + signing, gMSA |
| **NTP** | 123 | `monlist` açık | `restrict ... noquery`, güncel sürüm |
| **NFS** | 111/2049 | `no_root_squash`, `*` export | Host-bazlı export, `root_squash`, NFSv4+Kerberos |
| **SMTP** | 25 | VRFY/EXPN açık | VRFY/EXPN kapat, cevapları eşitle, rate limit |
| **DNS** | 53 | Kısıtsız zone transfer | `allow-transfer` + TSIG, split DNS |
| **IPsec** | 500 | Aggressive mode | Main mode, sertifika tabanlı kimlik |
| **VoIP/SIP** | 5060 | Anonim REGISTER | Kimlik doğrulama, rate limit, TLS |
| **FTP/TFTP** | 21/69 | Anonim giriş, kimliksiz TFTP | Anonim kapat, SFTP/FTPS, TFTP kaldır |

---

## Kurumsal seviyede ek önlemler

- **Ağ segmentasyonu:** Yönetim servislerini (SNMP, LDAP, SMB) ayrı VLAN'lara koy; iş istasyonları arası gereksiz servis trafiğini engelle. Bu hem enumeration'ı hem yanal hareketi zorlaştırır.
- **Perimeter sıkılaştırma:** NetBIOS, SMB, SNMP, NFS, RPC, LDAP portlarını internete **asla** açma. Bu servisler iç ağ servisleridir.
- **IDS/IPS ve SIEM:** Ping sweep, port tarama ve enumeration desenlerini (çok sayıda VRFY, AXFR istekleri, RID cycling, LDAP subtree sorguları) imza ve eşik kurallarıyla yakala.
- **Log ve denetim:** Oturum açma (4624/4625), paylaşım erişimi (5140/5145), dizin sorguları gibi olayları merkezi toplayıp korele et. ANONYMOUS LOGON + Type 3 gibi desenlere özel alarm koy.
- **Düzenli yapılandırma denetimi:** Varsayılan community string'ler, açık null session, kısıtsız zone transfer gibi klasik hataları periyodik taramayla (kendi enumeration'ını kendine uygulayarak) kontrol et.
- **En az yetki (least privilege):** Servis hesaplarına minimum yetki, paylaşımlara minimum erişim; bir hesap ele geçse bile enumeration'dan çıkan değer düşük olsun.

---

## Hızlı kontrol listesi

- [ ] Kullanılmayan servisler (NetBIOS, finger, TFTP, gereksiz SNMP) kapatıldı mı?
- [ ] Varsayılan community/parola/anonim erişimler kaldırıldı mı?
- [ ] SMBv1 kapalı, SMB signing zorunlu mu?
- [ ] SNMP v3'te mi, community'ler değiştirildi mi?
- [ ] LDAP anonim bind kapalı, LDAPS açık mı?
- [ ] DNS zone transfer yetkili sunuculara kısıtlı mı?
- [ ] SMTP VRFY/EXPN kapalı mı?
- [ ] NFS export'ları host-bazlı ve `root_squash` ile mi?
- [ ] Enumeration portları dış ağa kapalı mı?
- [ ] IDS/SIEM enumeration desenlerini yakalıyor mu?

---

## Özet

- Enumeration savunması dört ilkeye dayanır: **gereksizi kapat, anonim/varsayılanı kaldır, az bilgi sızdır, izle ve kısıtla**.
- Her protokolün kendi kritik hatası ve önlemi var (yukarıdaki tablo); detaylar ilgili konuların "Tespit ve Savunma" notlarında.
- Kurumsal katmanda **segmentasyon, perimeter sıkılaştırma, SIEM/IDS, denetim ve least privilege** enumeration'ı hem zorlaştırır hem görünür kılar.

---

Devamı:
- [Enumeration Nedir](../01-enumeration-concepts/00-Nedir.md)
- Her protokolün kendi "Tespit ve Savunma" notu ilgili klasörde.
