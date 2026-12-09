# Proxy Chaining ve Anonymizer

Proxy ve anonymizer kullanımı, tarama trafiğini **bir veya birden fazla ara sunucu üzerinden** geçirerek gerçek kaynağı gizleme yöntemidir. Hedefin loglarında saldırganın IP'si değil, son proxy'nin IP'si görünür. Birden fazla proxy'nin zincirlenmesine **proxy chaining** denir ve izi sürmeyi daha da zorlaştırır.

---

## Proxy neden kullanılır?

- **Kaynağı gizlemek:** Hedef, trafiğin asıl nereden geldiğini göremez.
- **İzi dağıtmak:** Zincirdeki her proxy yalnızca bir öncekini ve bir sonrakini bilir; tüm zinciri geri sürmek çok sayıda farklı yargı bölgesinden log gerektirir.
- **Coğrafi/erişim kısıtlarını aşmak:** Belirli bölgelerden gelen trafiğe izin veren hedeflere erişmek.
- **Filtre atlatma:** Bazı çıkış noktaları farklı kurallara tabidir.

---

## Proxy Chaining

Birden fazla proxy arka arkaya dizilir: `saldırgan → proxy1 → proxy2 → proxy3 → hedef`. Zincir uzadıkça anonimlik artar ama gecikme de artar ve tarama yavaşlar.

**proxychains (Linux):** Herhangi bir aracın (Nmap dahil) trafiğini bir proxy zincirinden geçirir. `/etc/proxychains4.conf` içinde proxy listesi tanımlanır.

```bash
proxychains nmap -sT -Pn 10.10.10.10
```

> **Not:** Proxychains üzerinden yalnızca **tam TCP bağlantısı kuran** taramalar (`-sT`) çalışır; raw paket gönderen SYN/UDP gibi teknikler proxy üzerinden geçmez. `-Pn` ile ping aşaması atlanır.

---

## Anonymizer'lar ve Tor

- **Anonymizer:** Kullanıcının kimliğini ve isteğin kaynağını gizleyen aracı hizmetler (web tabanlı anonymizer'lar, VPN'ler vb.).
- **Tor (The Onion Router):** Trafiği, her biri yalnızca komşu düğümleri bilen gönüllü röleler üzerinden katman katman şifreleyerek geçirir. Çıkış düğümünün (exit node) IP'si hedefte görünür.

```bash
proxychains nmap -sT -Pn 10.10.10.10     # proxychains Tor'a yönlendirilmişse trafik Tor üzerinden gider
```

---

## Tespit ve savunma

- **Bilinen proxy/Tor çıkış düğümü listelerini** engelle veya işaretle (threat intelligence beslemeleri bu IP'leri sağlar).
- Taramalar proxy üzerinden geldiğinde IP gizlense de **davranış deseni** (port tarama imzaları, eşik aşımı) hâlâ IDS'te görünür; savunmayı kaynak IP'ye değil davranışa dayandır.
- Kritik servislere erişimi coğrafi ve kaynak bazlı olarak sınırla; gereksiz bölgelerden gelen trafiği reddet.
- Gelişmiş anonimleştirme kullanılsa bile, hız ve desen tabanlı tespit (SIEM korelasyonu) taramayı yakalayabilir.
