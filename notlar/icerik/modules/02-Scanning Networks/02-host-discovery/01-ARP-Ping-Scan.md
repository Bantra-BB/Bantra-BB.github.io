# ARP Ping Scan

ARP ping scan, yerel ağdaki hostları **ARP (Address Resolution Protocol)** istekleriyle bulan tekniktir. Aynı yerel ağda (aynı broadcast domain) bulunan hostları keşfetmenin en hızlı ve en güvenilir yoludur.

---

## ARP nasıl çalışır?

Yerel ağda bir cihaza paket göndermek için onun IP adresini bilmek yetmez, **MAC adresini** de bilmek gerekir. ARP bu eşleştirmeyi yapar:

1. Gönderen, ağın tamamına (broadcast `ff:ff:ff:ff:ff:ff`) bir **ARP Request** yayınlar: "`10.10.10.5` kimde? MAC adresini bana söyle."
2. O IP'ye sahip host, kendi MAC adresini içeren bir **ARP Reply** ile doğrudan cevap verir.
3. Gönderen bu eşleşmeyi ARP önbelleğine (ARP cache) yazar.

Tarama mantığı buradan çıkar: bir IP için ARP Request gönderilir. **ARP Reply gelirse host ayaktadır.**

---

## Neden en güvenilir yöntem?

- **Firewall ile engellenmesi pratikte mümkün değildir.** ARP, Katman 2'de çalışır ve IP iletişiminin ön koşuludur. Host ARP'ye cevap vermezse ağda hiç iletişim kuramaz. Bu yüzden ICMP'yi engelleyen Windows firewall'u bile ARP'ye cevap verir.
- **Hızlıdır.** IP katmanındaki ping'lerde her paket için cevap gelmezse zaman aşımı beklenir. ARP'de cevap ya hemen gelir ya hiç gelmez.
- **Ek bilgi verir.** Cevaptaki MAC adresinin ilk yarısı (OUI) üreticiyi gösterir. Böylece `VMware`, `Cisco`, `Apple` gibi cihaz türleri hakkında fikir edinilir.

> **Kritik nokta:** ARP **router'lardan geçmez**. Bu teknik yalnızca saldırganın bağlı olduğu yerel ağ segmentinde çalışır. Uzak ağlar için ICMP, TCP veya UDP tabanlı yöntemler gerekir.

---

## Uygulama

**Nmap:**
```bash
nmap -sn -PR 10.10.10.0/24
```

Nmap, yerel ağdaki hedeflerde ARP'yi zaten varsayılan olarak kullanır; `-PR` bunu açıkça belirtir. ARP yerine IP tabanlı ping kullanmaya zorlamak için:

```bash
nmap -sn --disable-arp-ping 10.10.10.0/24
nmap -sn --send-ip 10.10.10.0/24
```

**arp-scan:**
```bash
sudo arp-scan --localnet
sudo arp-scan -I eth0 10.10.10.0/24
```

**netdiscover:**
```bash
sudo netdiscover -r 10.10.10.0/24        # aktif tarama
sudo netdiscover -p -i eth0              # pasif mod: paket göndermez, sadece ağdaki ARP trafiğini dinler
```

**Metasploit:**
```bash
msf6 > use auxiliary/scanner/discovery/arp_sweep
msf6 > set RHOSTS 10.10.10.0/24
msf6 > run
```

---

## Wireshark'ta görünümü

```
arp.opcode == 1      # ARP Request
arp.opcode == 2      # ARP Reply
```

Kısa sürede sıralı IP'ler için gelen yoğun ARP Request akışı, ARP taramasının tipik görüntüsüdür.

---

## Özet

- ARP Request gönderilir, **ARP Reply** gelirse host ayaktadır.
- Katman 2'de çalıştığı için firewall'la engellenemez; yerel ağda **en güvenilir** keşif yöntemidir.
- Sadece **aynı broadcast domain** içinde çalışır, router'ı geçemez.
- Nmap'te `-PR`. Yerel ağda bayrak verilmese de varsayılan olarak kullanılır.

---
