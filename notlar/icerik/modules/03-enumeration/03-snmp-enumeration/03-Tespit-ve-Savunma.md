# SNMP Enumeration — Tespit ve Savunma

SNMP'nin en büyük güvenlik sorunu, cihazların varsayılan community string'lerle (`public`/`private`) gelmesi ve v1/v2c'nin bu string'i düz metin taşımasıdır. Savunmanın özü şudur: SNMP gerekmiyorsa kapat, gerekiyorsa v3'e geç, erişimi kısıtla ve sorguları izle.

---

## Tespit: enumeration'ın izleri

| Teknik | Tipik iz |
|--------|----------|
| Community string brute force | Tek kaynaktan **161/UDP**'ye kısa sürede çok sayıda farklı community denemesi |
| `snmpwalk` ile ağaç dökme | Tek oturumda ardışık `GetNextRequest`/`GetBulkRequest` seli; tüm OID ağacının sırayla sorgulanması |
| Yanlış community | Agent'ın cevap vermediği, ama tekrarlayan deneme deseni |

**Wireshark filtreleri:**
```
snmp                                      # tüm SNMP trafiği
snmp.community != "beklenen_string"       # beklenmeyen community değerleri
```

**Olası alarm mantığı (SIEM):**
- Aynı kaynaktan kısa sürede birçok farklı community string → brute force.
- Normalde yalnızca NMS (yönetim sunucusu) agent'lara sorgu gönderir. NMS **dışındaki** bir IP'den gelen 161/UDP sorguları doğrudan şüphelidir; en güçlü tespit kuralı budur.
- Tek oturumda yüzlerce ardışık OID sorgusu → MIB walk.

**Snort kuralı örneği (NMS dışı SNMP erişimi):**
```
alert udp !$SNMP_MANAGERS any -> $HOME_NET 161 (msg:"Yetkisiz kaynaktan SNMP sorgusu"; sid:1000201; rev:1;)
```

`$SNMP_MANAGERS` yalnızca meşru yönetim sunucularını içerir; başka her kaynak alarm üretir.

---

## Savunma önlemleri

**Gerekmiyorsa kapat:**
- SNMP'ye ihtiyaç duymayan sunucu ve iş istasyonlarında SNMP agent/servisini kaldır veya devre dışı bırak. Kullanılmayan açık bir SNMP servisi sadece risktir.

**Varsayılan community string'leri değiştir:**
- `public` ve `private` değerlerini mutlaka değiştir. Yeni değerleri tahmin edilmesi zor, uzun ve rastgele seç (parola gibi davran).
- Read-write community string'i yalnızca gerçekten yazma gerekiyorsa tanımla. Çoğu izleme senaryosu sadece **read-only** ile çalışır.

**SNMPv3'e geç:**
- Mümkün olan her yerde v1/v2c yerine **SNMPv3** kullan ve **authPriv** seviyesini seç (kimlik doğrulama + şifreleme). Bu, community string'in düz metin dolaşması sorununu kökten çözer ve sniffing'i etkisiz kılar.

**Erişimi kısıtla:**
- Agent'ları yalnızca belirli yönetim sunucularından (NMS) gelen sorgulara cevap verecek şekilde yapılandır (ACL / `com2sec` / allowed hosts).
- Perimeter firewall'da **161 ve 162/UDP** portlarını dış ağa tamamen kapat. SNMP internete asla açık olmamalıdır.
- İç ağda SNMP trafiğini yalnızca yönetim VLAN'ı ile agent'lar arasında serbest bırak.

**Yazma erişimini sınırla:**
- RW gerekiyorsa bile, değiştirilebilir OID'leri yalnızca gerekli dallarla sınırla (view-based access control, SNMPv3 VACM).
- Grup politikasıyla Windows'ta SNMP SET işlemlerini kapat.

**İzle ve denetle:**
- SNMP sorgu loglarını ve 161/162 trafiğini SIEM'e aktar.
- NMS dışı kaynaklardan gelen SNMP sorgularına ve çok sayıda başarısız community denemesine korelasyon kuralı yaz.

---

## Hızlı kontrol listesi

- [ ] Gereksiz SNMP servisleri kapatıldı mı?
- [ ] `public`/`private` değiştirildi mi?
- [ ] v3 (authPriv) kullanılıyor mu, yoksa en azından v2c mi?
- [ ] RW community gerçekten gerekli mi, yoksa RO yeterli mi?
- [ ] 161/162 dış ağa kapalı mı?
- [ ] Agent'lar yalnızca NMS'den gelen sorguyu kabul ediyor mu?
- [ ] NMS dışı SNMP sorguları için alarm var mı?

---

## Özet

- En güçlü tespit: SNMP sorgusu normalde yalnızca **yönetim sunucusundan** gelir; başka kaynaktan gelen 161/UDP trafiği şüphelidir.
- Varsayılan `public`/`private` string'lerini değiştir, RW'yi mümkünse hiç kullanma.
- Mümkün olan her yerde **SNMPv3 authPriv**'e geç; bu, düz metin community sorununu çözer.
- 161/162 portlarını dış ağa kapat, agent erişimini NMS ile sınırla, sorguları SIEM'de izle.

---

Devamı:
- [SNMP Enumeration Nedir](00-Nedir.md)
- [Community String Keşfi](01-Community-String-Kesfi.md)
- [SNMP ile Bilgi Toplama](02-SNMP-ile-Bilgi-Toplama.md)
