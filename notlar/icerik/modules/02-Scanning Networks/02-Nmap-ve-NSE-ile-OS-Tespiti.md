# Nmap ve NSE ile OS Tespiti

TTL ve window analizi hızlı bir tahmin verir ama tek iki parametreye dayanır. Nmap'in OS tespiti ise hedefe **özel olarak tasarlanmış bir dizi TCP, UDP ve ICMP probe'u** gönderir, cevaplardaki onlarca parametreyi bir parmak izi olarak birleştirir ve bunu binlerce bilinen işletim sistemi imzasının bulunduğu **`nmap-os-db`** veritabanıyla karşılaştırır.

---

## Nmap OS tespiti nasıl çalışır?

Nmap, hedefe toplam 16 civarında probe gönderir. Bu probe'lar arasında farklı TCP seçenekleriyle SYN paketleri, açık ve kapalı portlara alışılmadık flag'li paketler, ICMP Echo istekleri ve kapalı bir UDP portuna gönderilen paket bulunur. Cevaplardan şu tür bilgiler toplanır:

- Başlangıç sequence numarası (ISN) üretme düzeni
- IPID üretme yöntemi
- TCP seçeneklerinin sırası ve değerleri
- TTL, window boyutu, DF biti
- Alışılmadık paketlere verilen cevaplar

> **Kritik nokta:** Güvenilir sonuç için hedefte en az **bir açık ve bir kapalı TCP portu** bulunmalıdır. Bu koşul sağlanmazsa Nmap sonucun güvenilmez olabileceği uyarısını verir.

---

## Uygulama

```bash
sudo nmap -O 10.10.10.10                       # OS tespiti
sudo nmap -O --osscan-guess 10.10.10.10        # kesin eşleşme yoksa en yakın tahminleri göster
sudo nmap -O --osscan-limit 10.10.10.0/24      # sadece açık ve kapalı portu olan hostlarda dene
sudo nmap -O --max-os-tries 1 10.10.10.10      # deneme sayısını sınırla (daha hızlı)
sudo nmap -A 10.10.10.10                       # OS + sürüm + script + traceroute
```

Örnek çıktı:
```
Device type: general purpose
Running: Linux 4.X|5.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5
OS details: Linux 4.15 - 5.8
Network Distance: 1 hop
```

---

## NSE ile OS tespiti

Nmap Scripting Engine, bazı servisler üzerinden çok daha **kesin** OS bilgisi verebilir. Çünkü bu servisler işletim sistemi bilgisini protokolün bir parçası olarak doğrudan paylaşır.

**SMB (Windows ve Samba):**
```bash
nmap --script smb-os-discovery -p 445 10.10.10.10
```

Örnek çıktı:
```
| smb-os-discovery:
|   OS: Windows Server 2016 Standard 14393
|   Computer name: DC01
|   NetBIOS computer name: DC01
|   Domain name: domain.local
|   FQDN: DC01.domain.local
```

Bu tek script; işletim sisteminin tam sürümünü, bilgisayar adını, domain adını ve FQDN'yi birlikte verir.

---

## Unicornscan ile OS tespiti

Unicornscan, asenkron çalışan bir tarama aracıdır. CEH'te OS tespiti için kullanımı, verbose çıktıdaki **TTL değerini** okumaya dayanır:

```bash
unicornscan 10.10.10.10 -Iv
```

Çıktıdaki cevap paketlerinde görülen TTL değeri, önceki notta işlenen tabloya göre yorumlanır: 128 civarı Windows, 64 civarı Linux.

---

## Özet

- Nmap, ~16 TCP/UDP/ICMP probe'una verilen cevapları birleştirip **`nmap-os-db`** ile karşılaştırır.
- `-O` OS tespiti yapar. `--osscan-guess` tahminleri gösterir, `--osscan-limit` uygun olmayan hostları atlar.
- Güvenilir sonuç için en az **bir açık ve bir kapalı port** gerekir.
- `smb-os-discovery` scripti Windows hostlarda tam OS sürümünü, bilgisayar adını ve domain'i verir.
- Unicornscan `-Iv` çıktısında TTL değerinden OS tahmini yapılır.
