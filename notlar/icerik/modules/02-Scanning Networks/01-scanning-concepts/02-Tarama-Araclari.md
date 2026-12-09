# Tarama Araçları

Scanning aşamasında kullanılan araçlar iki ana gruba ayrılır: hazır tarama tekniklerini tek komutla uygulayan **tarayıcılar** (Nmap, Masscan, Angry IP Scanner) ve paketleri flag flag elle oluşturmayı sağlayan **packet crafting** araçları (hping3). CEH sınavında en çok Nmap ve hping3 komutları sorulur; diğer araçlar daha çok adıyla ve ne işe yaradığıyla bilinmelidir.

Bu notta araçların genel mantığı var. Her tekniğin komutları ilgili konu notunda, toplu komut listesi ise `cheatsheets/nmap.md` içinde.

---

## Nmap

Nmap (Network Mapper), açık kaynaklı ve fiilen standart haline gelmiş ağ tarayıcısıdır. Host discovery, port tarama, servis/sürüm tespiti, OS tespiti ve script tabanlı zafiyet kontrolünü tek araçta toplar. **Zenmap** ise Nmap'in grafik arayüzüdür ve tarama sonuçlarından topoloji haritası çizebilir.

Temel kullanım şekli:

```bash
nmap [tarama türü] [seçenekler] <hedef>
```

Hedef tek IP, aralık veya subnet olabilir: `10.10.10.10`, `10.10.10.1-50`, `10.10.10.0/24`.

### Bayrak aileleri

Nmap'te yüzlerce seçenek var ama hepsi birkaç aileye ayrılır. Hangi harfin hangi aileye ait olduğunu bilmek, komutları ezberlemekten daha kalıcıdır:

| Aile | Bayraklar | Ne yapar |
|------|-----------|----------|
| Host discovery | `-sn`, `-PR`, `-PE`, `-PP`, `-PM`, `-PS`, `-PA`, `-PU`, `-PO`, `-Pn` | Port taramadan canlı host bulur (`-P` = ping türleri) |
| Port tarama | `-sS`, `-sT`, `-sU`, `-sA`, `-sF`, `-sN`, `-sX`, `-sM`, `-sI`, `-sY`, `-sZ` | Tarama tekniğini seçer (`-s` = scan) |
| Port seçimi | `-p 22,80`, `-p 1-1000`, `-p-`, `-F`, `--top-ports 100` | Hangi portların taranacağı |
| Servis / OS | `-sV`, `-O`, `-A` | Sürüm tespiti, OS tespiti, ikisi + script + traceroute |
| Script (NSE) | `-sC`, `--script <isim/kategori>` | Nmap Scripting Engine |
| Zamanlama | `-T0` … `-T5` | Paranoid'den Insane'e hız/gizlilik ayarı |
| Atlatma | `-f`, `--mtu`, `-D`, `-S`, `-g`, `--spoof-mac`, `--randomize-hosts`, `--badsum` | IDS/firewall atlatma teknikleri |
| Çıktı | `-oN`, `-oX`, `-oG`, `-oA` | Normal, XML, grep'lenebilir, hepsi |

### Zamanlama şablonları

| Şablon | İsim | Kullanım |
|--------|------|----------|
| `-T0` | Paranoid | IDS atlatma, paketler arası ~5 dk |
| `-T1` | Sneaky | IDS atlatma, paketler arası ~15 sn |
| `-T2` | Polite | Bant genişliğini ve hedefi yormaz |
| `-T3` | Normal | Varsayılan |
| `-T4` | Aggressive | Hızlı ve güvenilir ağlar için |
| `-T5` | Insane | Çok hızlı, doğruluktan ödün verir |

### NSE (Nmap Scripting Engine)

NSE, Nmap'e Lua ile yazılmış scriptler çalıştırma yeteneği kazandırır. Scriptler kategorilere ayrılır: `default`, `safe`, `discovery`, `version`, `vuln`, `auth`, `brute`, `intrusive`, `exploit`, `malware`, `dos`, `fuzzer`, `broadcast`, `external`.

```bash
nmap -sC 10.10.10.10                        # default kategorisi
nmap --script vuln 10.10.10.10              # zafiyet kontrolleri
nmap --script smb-os-discovery -p 445 10.10.10.10
```

---

## hping3

hping3, TCP/IP paketlerini istenen flag, port ve alan değerleriyle **elle oluşturan** bir komut satırı aracıdır. Nmap hazır tarama tekniklerini uygularken hping3 her paketin içeriğini doğrudan kontrol etmeyi sağlar. Bu yüzden firewall kurallarını test etmek, TCP davranışını gözlemlemek ve IDS atlatma denemeleri için kullanılır.

### Mod seçenekleri

| Bayrak | Mod |
|--------|-----|
| (yok) | TCP (varsayılan) |
| `-0` | Raw IP |
| `-1` | ICMP |
| `-2` | UDP |
| `-8` | Scan modu (port aralığı tarama) |
| `-9` | Listen modu |

### TCP flag seçenekleri

| Bayrak | Flag |
|--------|------|
| `-S` | SYN |
| `-A` | ACK |
| `-F` | FIN |
| `-P` | PSH |
| `-U` | URG |
| `-R` | RST |

### Sık kullanılan komutlar

```bash
hping3 -1 10.10.10.10                         # ICMP ping
hping3 -1 --icmp-ts 10.10.10.10               # ICMP timestamp isteği
hping3 -2 -p 53 10.10.10.10                   # UDP paketi (port 53)
hping3 -S -p 80 -c 1 10.10.10.10              # tek SYN paketi — SYN/ACK gelirse port açık
hping3 -A -p 80 -c 1 10.10.10.10              # ACK paketi — firewall testi
hping3 -F -P -U -p 80 10.10.10.10             # Xmas paketi (FIN+PSH+URG)
hping3 -8 1-1000 -S 10.10.10.10               # SYN ile 1-1000 port taraması
hping3 -1 --rand-dest 10.10.10.x -I eth0      # subnet'te rastgele hedeflere ICMP sweep
hping3 -S -p 80 -a 10.10.10.99 10.10.10.10    # kaynak IP'yi sahte göster (spoofing)
hping3 -Q -S -p 139 10.10.10.10               # sequence numaralarını topla
hping3 -9 HTTP -I eth0                        # gelen paketlerde "HTTP" imzasını dinle
```

> **Not:** `-c` gönderilecek paket sayısıdır, `-p` hedef port, `-I` arayüz. `--flood` paketleri cevap beklemeden olabildiğince hızlı gönderir. Bu DoS testlerinde kullanılır ve izinsiz ortamda kesinlikle kullanılmamalıdır.

---

## Metasploit

Metasploit sadece bir exploit framework'ü değil, içindeki **auxiliary** modüllerle tarama da yapabilir. Asıl avantajı, tarama sonuçlarını veritabanına kaydedip sonraki aşamalarda (exploitation) doğrudan kullanabilmesidir.

```bash
msf6 > db_nmap -sS -sV 10.10.10.0/24                   # Nmap'i çalıştır, sonucu DB'ye yaz
msf6 > use auxiliary/scanner/discovery/arp_sweep       # ARP ile canlı host bulma
msf6 > use auxiliary/scanner/discovery/udp_sweep       # UDP servis keşfi
msf6 > use auxiliary/scanner/portscan/syn              # SYN port taraması
msf6 > use auxiliary/scanner/portscan/tcp              # TCP connect taraması
msf6 > use auxiliary/scanner/portscan/xmas             # Xmas taraması
msf6 > use auxiliary/scanner/portscan/ack              # ACK firewall taraması
```

---

## Diğer araçlar

CEH'te adı geçen, sınavda "hangi araç ne yapar" şeklinde karşına çıkabilecek araçlar:

| Araç | Öne çıkan özelliği |
|------|-------------------|
| **Masscan** | Asenkron çalışır, çok büyük IP aralıklarını çok hızlı tarar |
| **RustScan** | Portları hızla bulur, sonra detay için Nmap'e devreder |
| **Unicornscan** | Asenkron TCP/UDP tarama ve OS tespiti (pasif fingerprinting) |
| **sx** | Komut satırından ARP, TCP, UDP, ICMP taramaları yapan hızlı tarayıcı |
| **Angry IP Scanner** | GUI tabanlı, hızlı IP ve port tarayıcı |
| **NetScanTools Pro** | Windows için ağ keşif ve tanılama araç seti |
| **MegaPing** | Ping, port tarama, traceroute gibi araçları bir arada sunar |
| **Advanced IP Scanner** | Windows'ta yerel ağdaki cihazları listeler |

### Mobil araçlar

Taramalar mobil cihazlardan da yapılabilir. **Fing**, **IP Scanner** ve **Network Scanner** gibi uygulamalar bağlı olunan ağdaki cihazları, açık portları ve üretici bilgisini listeler.

---

## Hangi araç ne zaman?

| İhtiyaç | Araç |
|---------|------|
| Genel amaçlı, detaylı tarama | Nmap |
| Çok büyük ağı hızlıca taramak | Masscan / RustScan |
| Tek tek paket oluşturup davranış gözlemlemek | hping3 |
| Sonuçları exploitation aşamasına taşımak | Metasploit (`db_nmap`) |
| Hızlı GUI taraması | Angry IP Scanner / Zenmap |

---

## Özet

- **Nmap** standart tarayıcıdır. Bayraklarını aile mantığıyla öğren: `-P*` discovery, `-s*` tarama türü, `-T*` zamanlama, `-o*` çıktı.
- **hping3** paket oluşturma aracıdır: `-1` ICMP, `-2` UDP, `-8` scan, `-9` listen; flagler `-S -A -F -P -U -R`.
- **Metasploit** auxiliary scanner modülleriyle tarama yapar ve sonuçları veritabanında tutar.
- Masscan/RustScan hız, Unicornscan asenkron tarama ve OS tespiti, Angry IP Scanner GUI kolaylığı için öne çıkar.

---
