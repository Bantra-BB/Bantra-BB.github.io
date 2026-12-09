# TCP Ping Scanları

ICMP'nin tamamen engellendiği ağlarda bile hostlar çoğu zaman **TCP üzerinden** dışarıya hizmet verir: web sunucusu 80/443'te, mail sunucusu 25'te dinler. TCP ping scan, bu portlara TCP paketleri gönderip gelen cevaptan hostun ayakta olduğunu anlar. Burada amaç portun açık olup olmadığını bulmak değil, **hostun herhangi bir cevap verip vermediğini** görmektir.

İki türü vardır: **TCP SYN Ping** ve **TCP ACK Ping**.

---

## TCP SYN Ping

Hedef porta **boş bir SYN paketi** gönderilir, yani bir bağlantı başlatılıyormuş gibi yapılır.

| Cevap | Yorum |
|-------|-------|
| SYN/ACK | Port açık, **host ayakta** |
| RST | Port kapalı ama **host ayakta** |
| Cevap yok | Host kapalı veya paket filtrelendi |

Port açıksa ve SYN/ACK gelirse Nmap bağlantıyı tamamlamaz, **RST** göndererek keser. Böylece 3-way handshake hiç tamamlanmaz ve uygulama loglarına bağlantı düşmez.

```bash
nmap -sn -PS 10.10.10.10                # varsayılan port 80
nmap -sn -PS22,80,443 10.10.10.0/24     # birden fazla port
hping3 -S -p 80 -c 1 10.10.10.10
```

> **Not:** Root/admin yetkisi yoksa Nmap raw SYN paketi oluşturamaz. Bunun yerine işletim sisteminin `connect()` çağrısıyla tam bir TCP bağlantısı dener.

---

## TCP ACK Ping

Hedef porta, var olmayan bir bağlantıya aitmiş gibi görünen **boş bir ACK paketi** gönderilir. Ortada kurulmuş bir bağlantı olmadığı için ayakta olan host bu beklenmedik pakete **RST** ile cevap verir.

| Cevap | Yorum |
|-------|-------|
| RST | **Host ayakta** (port açık da olsa kapalı da olsa) |
| Cevap yok | Host kapalı veya paket filtrelendi |

```bash
nmap -sn -PA 10.10.10.10                # varsayılan port 80
nmap -sn -PA80,443 10.10.10.0/24
hping3 -A -p 80 -c 1 10.10.10.10
```

---

## SYN mi ACK mi? Firewall türüne göre seçim

İki tekniğin asıl farkı, hangi firewall türünü atlatabildikleridir:

| Firewall türü | SYN Ping | ACK Ping |
|---------------|----------|----------|
| **Stateless** (sadece paket başlığına bakar, ör. "içeri gelen SYN'leri engelle") | Engellenir | **Geçer.** ACK, devam eden bir bağlantının parçası gibi görünür |
| **Stateful** (bağlantı durumunu takip eder) | İzin verilen portlarda **geçer** | Engellenir. Kayıtlı bir bağlantıya ait olmayan ACK düşürülür |

> **Kritik nokta:** Hangi firewall'la karşılaşılacağı baştan bilinmediği için ikisini birlikte kullanmak en mantıklısıdır. Nmap'in varsayılan keşfi de bu yüzden SYN (443) ve ACK (80) paketlerini birlikte gönderir:
> ```bash
> nmap -sn -PS443 -PA80 10.10.10.0/24
> ```

---

## Wireshark'ta görünümü

```
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.len == 0     # boş SYN'ler
tcp.flags == 0x010 && tcp.len == 0                           # boş ACK'ler
tcp.flags.reset == 1                                         # RST cevapları
```

Birçok farklı hostun aynı portuna (80/443) kısa sürede gelen boş SYN veya ACK paketleri, TCP ping sweep'in tipik görüntüsüdür.

---

## Özet

- TCP ping, ICMP kapalıyken hostu **TCP cevabıyla** tespit eder.
- **SYN Ping** (`-PS`): SYN/ACK veya RST gelirse host ayakta. Stateful firewall'larda izin verilen portlardan geçer.
- **ACK Ping** (`-PA`): RST gelirse host ayakta. Stateless firewall'ları atlatır, stateful olanlarda düşürülür.
- Varsayılan port her ikisinde de **80**. En iyi sonuç için ikisi birlikte kullanılır.

---
