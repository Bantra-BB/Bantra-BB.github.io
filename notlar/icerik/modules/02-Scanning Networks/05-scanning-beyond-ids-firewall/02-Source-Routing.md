# Source Routing

Source routing, bir IP paketinin hedefe giderken izleyeceği **rotayı gönderenin belirlemesidir**. Normalde yolu router'lar kendi tablolarına göre seçer. Source routing'de ise paketin IP başlığındaki options alanına geçeceği router'ların listesi yazılır. Saldırgan bu yolla paketi, filtreleme yapan bir cihazı dolanacak şekilde yönlendirmeye çalışır.

---

## Fikir

IP başlığının options kısmında iki ilgili seçenek vardır:
- **LSRR (Loose Source and Record Route):** Paketin belirtilen router'lardan geçmesi istenir, aralarda başka router'lar olabilir.
- **SSRR (Strict Source and Record Route):** Paket yalnızca listelenen router'lardan, tam sırayla geçmelidir.

Saldırının mantığı, paketi güvenilir sayılan bir yoldan veya filtrelemenin zayıf olduğu bir rotadan geçirerek firewall kurallarını atlamaktır.

> **Not:** Bu teknik büyük ölçüde **tarihsel öneme sahiptir**. Source routing'in kötüye kullanımı uzun süredir bilindiği için neredeyse tüm modern router ve firewall'lar source-routed paketleri varsayılan olarak düşürür. CEH'te kavram ve savunması olarak bilinmesi beklenir.

---

## Nmap

```bash
sudo nmap --ip-options "L 10.10.10.1 10.10.10.5" 10.10.10.10    # loose source routing
```

`--ip-options` ile IP options alanı elle doldurulur; `L` loose, `S` strict route anlamına gelir.

---

## Tespit ve savunma

- **Source-routed paketleri düşür.** Bu, modern cihazların çoğunda zaten varsayılandır.
  - Cisco: `no ip source-route`
  - Linux: `net.ipv4.conf.all.accept_source_route = 0`
- Firewall ve router loglarında IP options içeren paketleri izle; normal trafikte neredeyse hiç görülmez.
