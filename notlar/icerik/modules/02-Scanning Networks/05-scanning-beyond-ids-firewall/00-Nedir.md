# Scanning Beyond IDS and Firewall Nedir

Gerçek ağlarda tarama trafiği çoğu zaman bir **firewall** tarafından filtrelenir ve bir **IDS/IPS** tarafından izlenir. Standart bir Nmap taraması birkaç saniye içinde alarm üretebilir, kaynak IP engellenebilir ya da sonuçlar filtrelenmiş portlarla dolabilir. Bu bölümdeki teknikler, tarama paketlerini filtreleme ve tespit mekanizmalarından **geçirmek** veya taramanın **kaynağını gizlemek** için kullanılır.

---

## Firewall ve IDS neye bakar?

Atlatma tekniklerini anlamak için önce savunma cihazlarının nasıl karar verdiğini bilmek gerekir:

- **Firewall**, paketleri kaynak/hedef IP, port, protokol ve (stateful ise) bağlantı durumuna göre geçirir veya engeller.
- **IDS/IPS**, trafiği bilinen saldırı **imzalarıyla** (signature) ve **eşik değerleriyle** (ör. "10 saniyede 100 farklı port") karşılaştırır.

Atlatma teknikleri bu karar mekanizmalarındaki varsayımları hedef alır: imzanın görülemeyeceği kadar küçük paketler, güvenilir sayılan kaynak portlar, eşik değerinin altında kalan hız, gerçek kaynağı gizleyen sahte adresler.

---

## Teknikler — genel bakış

| Teknik | Hedeflediği zayıflık | Nmap |
|--------|---------------------|------|
| Packet Fragmentation | IDS'in parçalanmış paketleri birleştirmemesi | `-f`, `--mtu` |
| Source Routing | Paketin rotasının saldırgan tarafından belirlenmesi | `--ip-options` |
| Source Port Manipulation | Belirli kaynak portlara (53, 80) güvenen firewall kuralları | `-g`, `--source-port` |
| IP Address Decoy | Gerçek tarayıcıyı sahte kaynaklar arasında saklamak | `-D` |
| IP Address Spoofing | Kaynak IP'yi tamamen sahte göstermek | `-S` |
| MAC Address Spoofing | MAC tabanlı filtreleme ve izleme | `--spoof-mac` |
| Randomizing Host Order | Sıralı taramayı arayan IDS kuralları | `--randomize-hosts` |
| Sending Bad Checksums | Checksum doğrulamayan cihazları ortaya çıkarmak | `--badsum` |
| Proxy Servers / Anonymizers | Tarama kaynağını tamamen gizlemek | proxychains, Tor |

Bunlara ek olarak zamanlama (`-T0`, `-T1`) ve paketlere rastgele veri ekleme (`--data-length`) gibi seçenekler de imza ve eşik tabanlı tespiti zorlaştırır.

---

## Firewall varlığını anlamak

Atlatmaya geçmeden önce arada bir firewall olup olmadığını anlamak gerekir. Bunun için port ve servis keşfi bölümündeki **ACK flag probe scan** (`-sA`) kullanılır: RST dönen portlar filtresiz, cevap vermeyen portlar filtrelidir. Ayrıca `--badsum` ile checksum doğrulamayan bir cihazın varlığı tespit edilebilir.

---

## Özet

- Firewall'lar IP/port/protokol ve bağlantı durumuna, IDS'ler ise imza ve eşik değerlerine göre karar verir.
- Atlatma teknikleri bu karar mekanizmalarının varsayımlarını hedef alır: paket boyutu, kaynak port, kaynak adres, tarama sırası ve hız.
- Önce firewall'un varlığı ve türü (`-sA`) anlaşılır, sonra uygun atlatma tekniği seçilir.
