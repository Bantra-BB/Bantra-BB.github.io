# IPv6 Scan

IPv6, 128 bitlik adresleriyle IPv4'ün adres sıkıntısını çözen protokoldür. Birçok kurumsal ağda IPv6 varsayılan olarak etkin olduğu halde güvenlik politikaları ve izleme çoğunlukla yalnızca IPv4'e göre yapılandırılmıştır. Bu da IPv6'yı gözden kaçan bir saldırı yüzeyine dönüştürür: IPv4'te firewall arkasındaki bir servis, IPv6 üzerinden doğrudan erişilebilir olabilir.

---

## IPv6'da tarama neden farklı?

IPv4'te bir `/24` ağda 254 adres vardır ve hepsini sırayla yoklamak saniyeler sürer. IPv6'da standart bir alt ağ **/64**'tür. Bu da tek bir alt ağda **2⁶⁴ (yaklaşık 18 kentilyon)** adres demektir. Bu alanı ping sweep ile taramak pratikte imkânsızdır.

Bu yüzden IPv6'da hostlar "kaba kuvvetle" değil, adreslerin **başka yollardan öğrenilmesiyle** bulunur:

- **Multicast:** Yerel ağdaki tüm IPv6 hostlarını temsil eden **ff02::1** (all-nodes) adresine ping atılır. Ağdaki hostlar cevap verir.
- **Neighbor Discovery (NDP):** IPv6'da ARP'nin yerini alan protokoldür. Yerel ağdaki komşu tablosu doğrudan adresleri verir.
- **DNS:** `AAAA` kayıtları IPv6 adreslerini içerir.
- **Tahmin edilebilir adresler:** `::1`, `::10`, `::100` gibi elle atanmış basit adresler ya da MAC adresinden türetilen **EUI-64** adresleri.
- **Loglar, başlıklar ve sızan bilgiler:** E-posta başlıkları, web logları vb.

---

## Uygulama

**Yerel ağda IPv6 hostlarını bulma:**
```bash
ping -6 -c 2 ff02::1%eth0                              # all-nodes multicast ping
ip -6 neigh show                                       # komşu tablosu
sudo nmap -6 --script targets-ipv6-multicast-echo -e eth0
atk6-alive6 eth0                                       # THC-IPv6 araç seti
```

**Bilinen bir IPv6 adresini tarama (Nmap):**
```bash
sudo nmap -6 fe80::a00:27ff:fe12:3456%eth0
sudo nmap -6 -sS -sV 2001:db8::10
```

`-6` bayrağı Nmap'i IPv6 moduna alır. SYN, connect, UDP, sürüm tespiti ve OS tespiti gibi tarama türlerinin çoğu IPv6'da da çalışır.

---

## IPv6 adres türleri (hatırlatma)

| Önek | Tür | Açıklama |
|------|-----|----------|
| `fe80::/10` | Link-local | Sadece yerel ağ segmentinde geçerli, her arayüzde otomatik oluşur |
| `2000::/3` | Global unicast | İnternette yönlendirilebilir adresler |
| `fc00::/7` | Unique local | IPv4'teki özel (private) adreslerin karşılığı |
| `ff00::/8` | Multicast | `ff02::1` tüm hostlar, `ff02::2` tüm router'lar |
| `::1` | Loopback | IPv4'teki 127.0.0.1'in karşılığı |

---

## Özet

- IPv6'da bir /64 alt ağ **2⁶⁴** adres içerir. Ping sweep ile tarama pratikte imkânsızdır.
- Hostlar **multicast (ff02::1)**, **NDP**, **DNS AAAA** kayıtları ve tahmin edilebilir adresler üzerinden bulunur.
- Nmap'te `-6` ile IPv6 taraması yapılır. Tarama türlerinin çoğu IPv6'da da çalışır.
- IPv6 çoğu zaman IPv4 kadar sıkı korunmaz. Bu da onu atlanmaması gereken bir saldırı yüzeyi yapar.
