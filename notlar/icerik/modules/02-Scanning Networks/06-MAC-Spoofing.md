# MAC Address Spoofing

MAC address spoofing, ağ arayüzünün **MAC adresinin** geçici olarak başka bir değerle değiştirilmesidir. Taramada amaç; MAC tabanlı erişim kontrollerini (MAC filtering) aşmak, MAC'e göre tutulan logların izini bulanıklaştırmak veya ağda güvenilir bir cihazın kimliğine bürünmektir.

MAC adresi yalnızca **yerel ağ segmentinde** anlamlıdır (router'ı geçmez), bu yüzden bu teknik aynı ağdaki taramalarda geçerlidir.

---

## Fikir

Her ağ kartının üreticiden gelen bir MAC adresi vardır ama bu değer yazılımla değiştirilebilir. Bazı ağlar yalnızca listelenen MAC adreslerinin bağlanmasına izin verir (MAC filtering); saldırgan izinli bir cihazın MAC'ini taklit ederek bu kontrolü aşabilir. Ayrıca switch'teki port güvenliği ve loglar MAC bazlı tutulduğundan, sahte MAC gerçek cihazı gizler.

---

## Uygulama

**Nmap (tarama sırasında):**
```bash
sudo nmap --spoof-mac 0 10.10.10.10              # rastgele MAC
sudo nmap --spoof-mac Cisco 10.10.10.10          # belirli bir üreticinin MAC öneki
sudo nmap --spoof-mac 00:11:22:33:44:55 10.10.10.10
```

**İşletim sistemi düzeyinde (Linux):**
```bash
sudo ip link set eth0 down
sudo macchanger -r eth0            # rastgele
sudo macchanger -m 00:11:22:33:44:55 eth0
sudo ip link set eth0 up
```

---

## Tespit ve savunma

- **Dynamic ARP Inspection (DAI)** ve switch **port security:** Bir porta bağlı MAC sayısını sınırlar ve MAC-IP eşleşmelerini doğrular.
- **802.1X** ile port tabanlı kimlik doğrulama: MAC filtrelemeye göre çok daha güçlüdür; MAC taklidi tek başına yetmez.
- **arpwatch / IDS:** Aynı MAC'in farklı portlarda görünmesi veya bilinen bir MAC'in beklenmedik yerde belirmesi alarm üretir.
- MAC filtering'e tek savunma olarak güvenme; kolay atlatılır.
