# Network Scanning Nedir

Network scanning (ağ taraması), hedef ağ hakkında **aktif olarak** bilgi toplama aşamasıdır. Footprinting aşamasında hedefe dokunmadan (OSINT, DNS, WHOIS) toplanan bilgiler bir harita çıkarır; scanning ise bu haritadaki sistemlere doğrudan paket gönderip gelen cevaplardan **hangi hostların ayakta olduğunu, hangi portların açık olduğunu ve hangi servislerin çalıştığını** ortaya koyar.

Footprinting'den temel farkı: scanning sırasında hedefe paket gider. Yani iz bırakır, loglara düşer ve IDS/firewall tarafından fark edilebilir. Bu yüzden scanning, saldırganın hedefle ilk "temas ettiği" aşama olarak düşünülebilir.

---

## Scanning'in amaçları

Bir tarama sonunda cevabı aranan sorular şunlardır:

- **Canlı hostlar:** Ağda hangi IP adresleri aktif?
- **Açık portlar:** Bu hostlarda hangi TCP/UDP portları dinlemede?
- **Servisler ve sürümler:** Açık portlarda hangi servis, hangi sürümle çalışıyor? (örn. `OpenSSH 8.2p1`, `Apache 2.4.41`)
- **İşletim sistemi ve mimari:** Host Windows mu, Linux mu, ağ cihazı mı?
- **Zafiyetler:** Tespit edilen servis ve sürümlerde bilinen açıklar var mı?
- **Ağ topolojisi:** Firewall, router gibi filtreleme cihazları nerede, trafik nasıl yönleniyor?

Bu soruların cevabı, bir sonraki aşama olan **enumeration** ve sonrasında **vulnerability analysis** için hedef listesini oluşturur.

---

## Tarama türleri

CEH, taramayı üç ana türe ayırır:

| Tür | Amaç | Örnek çıktı |
|-----|------|-------------|
| **Network scanning** | Ağdaki canlı hostları ve IP adreslerini bulmak | `10.10.10.5`, `10.10.10.12` ayakta |
| **Port scanning** | Bir hosttaki açık portları ve servisleri bulmak | `22/tcp open ssh`, `80/tcp open http` |
| **Vulnerability scanning** | Servislerdeki bilinen zafiyetleri tespit etmek | `Apache 2.4.49 — CVE-2021-41773` |

Pratikte bu üçü sırayla ilerler: önce kim ayakta (network), sonra ayakta olanlarda ne açık (port), en son açık olanlarda ne zayıf (vulnerability).

---

## Metodoloji içindeki yeri

```
Footprinting & Recon  →  Scanning  →  Enumeration  →  Vulnerability Analysis  →  System Hacking
   (pasif, temassız)     (aktif)       (derin bilgi)
```

Modül boyunca izlenecek scanning akışı da kendi içinde adımlara bölünür:

1. **Host discovery:** Canlı hostları bul (ARP, ICMP, TCP/UDP ping taramaları).
2. **Port ve servis keşfi:** Açık portları ve üzerlerindeki servisleri bul (SYN, Connect, UDP, Xmas vb. taramalar).
3. **OS discovery:** İşletim sistemini tespit et (banner grabbing, TTL/TCP window analizi, Nmap OS detection).
4. **IDS/firewall atlatma:** Filtreli ortamlarda tespit edilmeden tarama yap (fragmentation, decoy, spoofing vb.).
5. **Savunma:** Her adımın nasıl tespit edileceği ve engelleneceği.

> **Not:** CEH'in eski sürümlerinde "ağ diyagramı çizme" de ayrı bir adımdı. Bugün bu iş çoğunlukla tarama araçlarının topoloji çıktıları (Zenmap topology, Network Topology Mapper vb.) üzerinden yapılır.

---

## Scanning neden "gürültülüdür"?

Her tarama paketi hedefte bir iz bırakabilir:

- Firewall ve IDS/IPS, kısa sürede çok sayıda porta gelen bağlantı denemelerini **port scan** olarak işaretler.
- Tamamlanan TCP bağlantıları (Connect scan) uygulama loglarına düşer.
- Alışılmadık flag kombinasyonları (FIN, NULL, Xmas) IDS imzalarına takılır.

Bu yüzden tarama türü seçimi; hız, doğruluk ve **gizlilik** arasında bir dengedir. Hangi taramanın neden daha sessiz olduğunu anlamak için önce TCP'nin bağlantıyı nasıl kurduğunu bilmek gerekir.

---

## Özet

- Scanning, hedefe **aktif olarak** paket gönderip canlı hostları, açık portları, servisleri, OS'u ve zafiyetleri bulma aşamasıdır.
- Üç tür: **network**, **port**, **vulnerability** scanning.
- Footprinting'den sonra, enumeration'dan önce gelir.
- Her tarama iz bırakır. Tarama türü seçimi hız, doğruluk ve gizlilik arasında bir tercihtir.
