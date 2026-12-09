# OS Discovery — Tespit ve Savunma

İşletim sistemi tespitine karşı savunmanın amacı, saldırganın **kesin bir parmak izi elde etmesini zorlaştırmak** ve servislerin kendiliğinden bilgi sızdırmasını engellemektir. Tamamen gizlemek mümkün olmasa da sürüm bilgisinin açıkça verilmemesi, saldırganın doğru exploit'i seçmesini önemli ölçüde zorlaştırır.

---

## Tespit

Nmap'in OS tespiti, normal trafikte görülmeyen paketler gönderdiği için IDS'ler tarafından tanınabilir:

- Aynı kaynaktan kısa sürede gelen, farklı TCP seçenekleriyle oluşturulmuş SYN paketleri
- Açık porta gönderilen **flag'siz (NULL)** veya **SYN+FIN+PSH+URG** gibi geçersiz kombinasyonlar
- Kapalı bir UDP portuna gelen, içeriği belirli bir karakterle doldurulmuş UDP paketi
- Alışılmadık kod değerlerine sahip ICMP Echo istekleri

Snort ve Suricata'nın hazır kural setlerinde Nmap OS fingerprinting probe'ları için imzalar bulunur. Ayrıca port taraması hemen ardından gelen bu probe'lar, SIEM'de korele edilerek "tarama + OS tespiti" olarak işaretlenebilir.

---

## Banner grabbing'e karşı önlemler

**Banner'ları kapat veya değiştir.** Servisler sürüm bilgisi döndürmemelidir.

**Apache:**
```apache
ServerTokens Prod        # "Server: Apache" — sürüm ve OS bilgisi yok
ServerSignature Off      # hata sayfalarında sunucu imzası gösterilmez
```

**Nginx:**
```nginx
server_tokens off;       # "Server: nginx" — sürüm yok
```

**IIS:** `web.config` içinde `removeServerHeader="true"` (IIS 10 ve üstü) kullanılır. Ayrıca `X-Powered-By` ve `X-AspNet-Version` başlıkları kaldırılır.

**PHP:**
```ini
expose_php = Off         # X-Powered-By: PHP/x.x başlığını kaldırır
```

**OpenSSH (Debian/Ubuntu):**
```
DebianBanner no          # banner'daki dağıtım bilgisini gizler
```

Diğer önlemler:
- **Gereksiz servisleri kapat.** Çalışmayan servis banner da vermez.
- **Dosya uzantılarını gizle.** URL rewriting ile `.aspx`, `.php` gibi uzantılar gösterilmez. Böylece kullanılan teknoloji ilk bakışta anlaşılmaz.
- **Sahte banner kullan.** Bazı ortamlarda yanıltıcı banner'lar saldırganı yanlış exploit'e yönlendirmek için kullanılır (security through obscurity'dir, tek başına savunma sayılmamalıdır).
- **Hata sayfalarını özelleştir.** Varsayılan hata sayfaları sunucu ve sürüm bilgisini sızdırır.

---

## TCP/IP parmak izine karşı önlemler

- **Firewall'da geçersiz paketleri engelle.** Nmap'in probe'larının çoğu alışılmadık flag kombinasyonları içerir. Stateful firewall ve "invalid" paketleri düşüren kurallar bu probe'ların cevapsız kalmasını sağlar.
- **Packet normalization (scrubbing) kullan.** OpenBSD `pf` scrub gibi özellikler; TTL, IPID ve TCP seçeneklerini normalleştirerek arkadaki sistemlerin parmak izini bulanıklaştırır.
- **Varsayılan değerleri değiştir.** Linux'ta varsayılan TTL değiştirilebilir. Bu, basit TTL analizini yanıltır.
  ```bash
  sysctl -w net.ipv4.ip_default_ttl=128
  ```
- **IDS/IPS kullan.** OS fingerprinting imzalarını tespit edip kaynağı engelleyebilir.
- **Sistemleri güncel tut.** İşletim sistemi tespit edilse bile eşleşen bilinen bir zafiyet bulunmasın.

---

## Özet

- Nmap OS probe'ları alışılmadık paketler içerdiği için IDS imzalarıyla tespit edilebilir.
- Banner'ları gizle: Apache `ServerTokens Prod` + `ServerSignature Off`, Nginx `server_tokens off`, PHP `expose_php = Off`, IIS'te Server başlığını kaldır.
- Gereksiz servisleri kapat, dosya uzantılarını ve varsayılan hata sayfalarını gizle.
- Geçersiz paketleri firewall'da düşür, packet normalization kullan, sistemleri güncel tut.
