# Packet Fragmentation

Packet fragmentation, tarama paketlerinin IP katmanında **küçük parçalara (fragment)** bölünerek gönderilmesidir. TCP başlığı birden fazla parçaya dağıldığında, parçaları birleştirmeden tek tek inceleyen bir IDS başlığın tamamını göremez ve taramayı imzayla eşleştiremez. Hedef host ise parçaları birleştirip paketi normal şekilde işler.

---

## Fikir

Normalde SYN paketinin tüm TCP başlığı (port, flag'ler) tek pakettedir ve IDS bunu kolayca "SYN scan" olarak tanır. Parçalama, bu başlığı birkaç küçük IP parçasına yayar. Reassembly yapmayan bir IDS hiçbir parçada tam imzayı göremez.

İki sınır durumu:
- **Reassembly yapan modern IDS/IPS** (Snort `frag3`, Suricata `defrag`) parçaları birleştirir, bu yüzden teknik tek başına eski/zayıf cihazlara karşı etkilidir.
- Aşırı küçük parçalar bazı ağ cihazları tarafından doğrudan düşürülür.

---

## Nmap bayrakları

| Bayrak | Anlamı |
|--------|--------|
| `-f` | 8 byte'lık parçalara böl |
| `-ff` | 16 byte'lık parçalara böl |
| `--mtu <değer>` | Parça boyutunu elle belirle (8'in katı olmalı) |

```bash
sudo nmap -sS -f 10.10.10.10
sudo nmap -sS --mtu 16 10.10.10.10
```

---

## Tespit ve savunma

- **Reassembly yapan IDS/IPS kullan.** Snort `frag3` ve Suricata'nın defrag motoru parçaları birleştirip imza eşleştirmesini parça üstünden değil, tam paket üstünden yapar.
- Firewall'da **aşırı küçük veya anormal parçalı** paketleri düşür.
- **Wireshark filtresi:** `ip.flags.mf == 1 || ip.frag_offset > 0` — parçalı trafiği gösterir; normal kullanımda nadir olduğu için yoğunluğu şüphelidir.
