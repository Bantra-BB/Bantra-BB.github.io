# TTL ve TCP Window Analizi

İşletim sistemini tahmin etmenin en basit yolu, hedeften gelen tek bir paketin iki alanına bakmaktır: IP başlığındaki **TTL** ve TCP başlığındaki **window size**. Her işletim sistemi bu alanlar için farklı varsayılan değerler kullanır. Bu yöntem bir araç bile gerektirmez. Bir `ping` çıktısı ya da Wireshark'taki tek bir paket yeterlidir.

---

## TTL (Time To Live)

TTL, IP paketinin ağda sonsuza kadar dolaşmasını önleyen bir sayaçtır. Paketi gönderen sistem TTL'e bir başlangıç değeri verir. Paketin geçtiği **her router bu değeri 1 azaltır**. Değer 0'a ulaşırsa paket düşürülür.

İşletim sistemleri farklı başlangıç TTL değerleri kullanır. Hedeften gelen paketteki TTL, bu başlangıç değerinden aradaki router sayısı kadar eksik olur. Bu yüzden görülen değer **bir üstteki standart başlangıç değerine yuvarlanır**:

| Görülen TTL | Muhtemel başlangıç | Muhtemel OS |
|-------------|--------------------|-------------|
| 64 veya biraz altı | 64 | Linux / Unix / macOS |
| 128 veya biraz altı | 128 | Windows |
| 255 veya biraz altı | 255 | Cisco / ağ cihazları, Solaris |

```bash
ping -c 1 10.10.10.10
# 64 bytes from 10.10.10.10: icmp_seq=1 ttl=63    → 64'e yuvarlanır, 1 hop uzakta bir Linux
# 64 bytes from 10.10.10.20: icmp_seq=1 ttl=127   → 128'e yuvarlanır, 1 hop uzakta bir Windows
```

---

## TCP Window Size

TCP window size, alıcının onay (ACK) göndermeden kabul edebileceği veri miktarını belirtir. İşletim sistemleri bağlantı başlangıcında (SYN veya SYN/ACK paketlerinde) farklı varsayılan window değerleri kullanır.

---

## CEH tablosu

CEH'in OS tespiti için verdiği referans değerler:

| İşletim Sistemi | TTL | TCP Window Size |
|-----------------|-----|-----------------|
| Linux | 64 | 5840 |
| FreeBSD | 64 | 65535 |
| OpenBSD | 255 | 16384 |
| Windows | 128 | 65,535 byte – 1 GB |
| Cisco Router | 255 | 4128 |
| Solaris | 255 | 8760 |
| AIX | 255 | 16384 |

> **Not:** Bu değerler sürüme ve yapılandırmaya göre değişebilir. Örneğin modern Linux çekirdekleri 5840 yerine 29200 veya 64240 gibi değerler kullanır. TTL tek başına güçlü bir ipucudur. Window değeri ise destekleyici bilgi olarak kullanılmalıdır. Kesin sonuç için Nmap gibi çok sayıda parametreyi birlikte değerlendiren araçlar gerekir.

---

## Wireshark ile analiz

Hedefe bir bağlantı başlatılır (ör. `nc -nv 10.10.10.10 80` veya bir tarayıcıdan sayfa açmak) ve hedeften gelen **SYN/ACK** paketi incelenir:

- **Internet Protocol** katmanında → `Time to Live`
- **Transmission Control Protocol** katmanında → `Window`

Kullanışlı filtreler:
```
ip.src == 10.10.10.10 && tcp.flags.syn == 1 && tcp.flags.ack == 1     # hedefin SYN/ACK'leri
ip.ttl <= 64                                                           # TTL'i 64 ve altı olan paketler
```

---

## Özet

- Router'lar her geçişte TTL'i 1 azaltır. Görülen TTL **bir üstteki standart değere** (64 / 128 / 255) yuvarlanır.
- **64** → Linux/Unix, **128** → Windows, **255** → Cisco ve ağ cihazları, Solaris.
- TCP window size destekleyici ipucudur: Linux **5840**, Windows **65535 – 1 GB**, Cisco **4128**.
- Hedefin **SYN/ACK** paketindeki TTL ve window değerleri Wireshark'ta okunur.
