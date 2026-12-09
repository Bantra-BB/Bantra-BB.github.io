# Scanning Beyond IDS and Firewall — Tespit ve Savunma

Bu not, bölümdeki tüm atlatma tekniklerine karşı savunmayı tek yerde toplar. Temel ilke şudur: **atlatma teknikleri IP ve imza tabanlı basit kuralları hedef alır, bu yüzden savunma da imzadan çok davranışa ve durum takibine dayanmalıdır.** Tek bir paketi "temiz" görünse de, bir kaynağın toplam davranışı taramayı ele verir.

---

## Tekniklere karşı önlemler — özet tablo

| Teknik | Başlıca savunma |
|--------|-----------------|
| Packet Fragmentation | Reassembly yapan IDS/IPS (Snort frag3, Suricata defrag); anormal küçük parçaları düşür |
| Source Routing | Source-routed paketleri düşür (`no ip source-route`, `accept_source_route=0`) |
| Source Port Manipulation | Stateful firewall; kaynak porta göre istisna yazma |
| IP Decoy | SIEM korelasyonu; eşzamanlı çok kaynaklı aynı deseni yakala |
| IP Spoofing | Ingress/egress filtreleme, uRPF; TTL/IPID tutarsızlığını izle |
| MAC Spoofing | 802.1X, Dynamic ARP Inspection, port security |
| Randomize Host Order | Kaynak başına toplam bağlantı/port eşiği (sıralamaya bakmayan kurallar) |
| Bad Checksum | Cihazlarda checksum doğrulamasını zorunlu kıl |
| Proxy / Anonymizer | Bilinen proxy/Tor çıkışlarını engelle; davranış tabanlı tespit |

---

## Katmanlı savunma

**Firewall:**
- Varsayılan politika **deny all**; yalnızca gerekli port, protokol ve kaynaklara izin ver.
- **Stateful** inceleme kullan: bağlantı durumuna uymayan ACK, FIN, anormal flag'li ve sahte "cevap" paketleri düşürülür.
- Geçersiz ve anormal paketleri (bad checksum, kötü flag kombinasyonu, aşırı parçalı) sessizce **drop** et.

**IDS/IPS:**
- İmza + **eşik (threshold)** + **anomali** tespitini birlikte kullan.
- Parça birleştirme ve akış yeniden kurma (stream reassembly) açık olmalı.
- Uzun zaman pencereli, yavaş ve dağıtık taramaları yakalayacak kurallar ekle.

**Ağ tasarımı:**
- Ağı segmentlere böl (VLAN); bir segmentteki tarama tüm ağı göremesin.
- Anti-spoofing (ingress/egress filtering, uRPF) ağ kenarında zorunlu olsun.
- **Honeypot / darknet IP'ler** yerleştir: kullanılmayan adreslere gelen her paket yüksek güvenle tarama işaretidir.

**İzleme ve müdahale:**
- Firewall, IDS ve sunucu loglarını **SIEM**'de korele et; kaynağı gizlense de davranış deseninden taramayı çıkar.
- Tekrarlayan tarama kaynaklarını otomatik engelleme (IPS/fail2ban benzeri) ile kısa devreye al.
- Kendi ağını düzenli tara; saldırgandan önce açık ve yanlış yapılandırmaları gör.

---

## Özet

- Atlatma teknikleri IP ve imza tabanlı basit kuralları zorlar; savunma **durum takibi + davranış/anomali + korelasyona** dayanmalıdır.
- Reassembly yapan IDS, stateful firewall, anti-spoofing ve segmentasyon temel yapı taşlarıdır.
- Kaynak gizlense bile (decoy, spoofing, proxy) tarama **davranışı** görünür kalır; tespiti kaynak IP'ye değil desene bağla.
- Honeypot/darknet IP'ler ve SIEM korelasyonu, gizli ve yavaş taramaları yakalamanın en etkili yollarıdır.
