# SSDP ve List Scan

Bu notta birbirinden bağımsız iki teknik var: **SSDP scan**, UPnP destekli cihazları ve açıklarını bulur. **List scan** ise hedefe hiç paket göndermeden hedef listesini ve isimlerini çıkarır.

---

## SSDP Scan

**SSDP (Simple Service Discovery Protocol)**, **UPnP (Universal Plug and Play)** cihazlarının ağda birbirini otomatik olarak bulmasını sağlayan protokoldür. Router'lar, akıllı TV'ler, yazıcılar, IP kameralar ve medya sunucuları SSDP kullanır.

- **UDP 1900** portu üzerinde çalışır.
- Cihaz keşfi için **239.255.255.250** multicast adresine **M-SEARCH** isteği gönderilir.
- UPnP destekli cihazlar, kendi açıklama dosyalarının (XML) adresiyle cevap verir. Bu cevaplarda cihaz modeli, üretici, yazılım sürümü ve sunulan servisler bulunur.

Saldırgan açısından değeri şudur: cevaplardan elde edilen model ve sürüm bilgisi, UPnP uygulamalarındaki bilinen zafiyetlerle (buffer overflow, yetkisiz port yönlendirme vb.) eşleştirilebilir. Ayrıca internete açık SSDP servisleri, **DDoS amplification** saldırılarında yansıtıcı olarak kullanılabilir.

**Nmap:**
```bash
sudo nmap -sU -p 1900 --script upnp-info 10.10.10.10
sudo nmap --script broadcast-upnp-info
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/upnp/ssdp_msearch
msf6 > set RHOSTS 10.10.10.0/24
msf6 > run
```

---

## List Scan

List scan, belirtilen hedef aralığındaki her IP'yi **sadece listeler** ve isteğe bağlı olarak **reverse DNS** sorgusuyla host isimlerini çözer. Hedef hostlara **hiçbir paket gönderilmez**. Ne ping, ne port taraması yapılır.

```bash
nmap -sL 10.10.10.0/24          # her IP'yi listeler, reverse DNS ile isimleri çözer
nmap -sL -n 10.10.10.0/24       # DNS çözümlemesi de yapmaz, sadece IP listesi
```

Örnek çıktı:
```
Nmap scan report for 10.10.10.1
Nmap scan report for dc01.domain.local (10.10.10.5)
Nmap scan report for web-prod.domain.local (10.10.10.12)
```

Kullanım alanları:

- **Hedef aralığını doğrulama:** Tarama başlamadan önce kapsamın doğru girildiğinden ve yanlışlıkla kapsam dışı IP'lerin taranmayacağından emin olmak.
- **İsimlerden bilgi çıkarma:** `dc01`, `web-prod`, `backup-srv` gibi isimler, hangi IP'nin ne işe yaradığını tarama yapmadan gösterir.

> **Not:** List scan hedefe paket göndermez ama reverse DNS sorguları **DNS sunucusuna** gider. Hedef kendi DNS sunucusunu işletiyorsa sorgular onun loglarında görülebilir. `-n` ile tamamen sessiz kalınır.

---

## Özet

- **SSDP:** UDP **1900**, multicast **239.255.255.250**, **M-SEARCH** isteği. UPnP cihazlarının model ve sürüm bilgisini ortaya çıkarır.
- **List scan** (`-sL`): hedefe paket göndermez, IP'leri listeler ve reverse DNS ile isimleri çözer.
- List scan, kapsamı doğrulamak ve host isimlerinden bilgi çıkarmak için kullanılır.
