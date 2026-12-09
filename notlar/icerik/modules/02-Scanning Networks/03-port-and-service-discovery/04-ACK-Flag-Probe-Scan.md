# ACK Flag Probe Scan

ACK flag probe scan, hedefe **yalnızca ACK flag'i set edilmiş** paketler gönderen tekniktir. Diğer taramalardan farklı olarak asıl amacı bir portun açık olup olmadığını bulmak değil, **arada bir firewall olup olmadığını ve firewall'un stateful olup olmadığını** anlamaktır. Yani firewall kural setini haritalamak için kullanılır.

---

## Nasıl çalışır?

Ortada kurulmuş bir bağlantı olmadığı için, hedef host bu beklenmedik ACK paketine port açık da olsa kapalı da olsa **RST** ile cevap verir. Dolayısıyla RST gelmesi portun durumunu değil, **paketin hedefe ulaşabildiğini** gösterir.

| Cevap | Yorum |
|-------|-------|
| RST | Port **filtresiz** (unfiltered). Paket hedefe ulaştı, arada engelleyen bir firewall yok |
| Cevap yok / ICMP Unreachable | Port **filtreli** (filtered). Arada paketi düşüren stateful bir firewall var |

> **Kritik nokta:** ACK scan **open/closed ayrımı yapmaz**. Sonuç yalnızca **filtered / unfiltered** olur. Stateful bir firewall, kayıtlı bir oturuma ait olmayan ACK'leri düşüreceği için ACK scan firewall'un varlığını ve türünü ortaya çıkarır.

---

## Uygulama

**Nmap:**
```bash
sudo nmap -sA 10.10.10.10
sudo nmap -sA -p 22,80,443 10.10.10.10
```

**hping3:**
```bash
hping3 -A -p 80 -c 1 10.10.10.10
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/portscan/ack
```

---

## RST paketinden port durumu çıkarma

CEH, ACK probe cevabı olarak gelen RST paketinin başlığını inceleyerek bazı sistemlerde açık portları tahmin etmeyi sağlayan iki yöntemden de bahseder. Bu yöntemler özellikle eski BSD tabanlı sistemlerde işe yarar:

**TTL tabanlı analiz:** Gelen RST paketlerinin TTL değerleri karşılaştırılır. Bir portun RST'sindeki TTL, diğer portlara göre daha **düşükse** (ör. 64'ün altında), o port açık olabilir.

**Window tabanlı analiz:** RST paketlerindeki TCP window değerine bakılır. Window değeri **sıfırdan farklıysa** port açık, sıfırsa kapalı olabilir.

Nmap'te window tabanlı yöntemin karşılığı **window scan**'dir:
```bash
sudo nmap -sW 10.10.10.10
```

Window scan, ACK scan gibi çalışır ama RST'deki window değerine bakarak sonucu open/closed olarak raporlar. Her sistemde güvenilir değildir.

---

## Özet

- Yalnızca **ACK** flag'li paket gönderilir. Amaç port durumu değil **firewall haritalamaktır**.
- RST → **unfiltered**, cevap yok / ICMP unreachable → **filtered**.
- Stateful firewall'lar, oturuma ait olmayan ACK'leri düşürdüğü için kendini ele verir.
- RST'deki **TTL** ve **window** değerleri bazı sistemlerde açık portları gösterebilir (`-sW`).
