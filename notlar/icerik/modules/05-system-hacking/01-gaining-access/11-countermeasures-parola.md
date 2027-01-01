# Parola Kırmaya Karşı Savunma (Countermeasures)

Parola kırma saldırılarına karşı savunma; **parola politikası, güvenli saklama, protokol sertleştirme, erişim kontrolleri ve izleme** olmak üzere birkaç katmanda ele alınır.

---

## Parola politikası ve hijyen

- Parola değişiminde **aynı parolanın tekrar kullanımını** engelle; **sözlükte bulunan** parolaları yasakla.
- Parolaları güvensiz konumda saklama; sistemlerin **varsayılan parolalarını** kullanma.
- **8-12 alfanümerik karakter**, büyük/küçük harf + rakam + sembol karışımı kullan — parola ne kadar karmaşıksa o kadar zor kırılır.
- Parola değişim politikasını **~30 güne** ayarla (ama güvenlik-kullanılabilirlik dengesini gözet; parolayı yazmaya itecek aşırı sıklıktan kaçın).
- **Parola paylaşımını** yasakla; yüksek yetkili hesapları (administrator) **yeniden adlandır** (otomatik parola tahmin programlarına karşı).
- Kullanıcılara parola güvenliği eğitimi ver; **passphrase** kullanımını teşvik et; parola yöneticisi kullandır.

---

## Güvenli saklama ve şifreleme

- Uygulamaların parolayı **bellekte veya diskte cleartext** tutmamasını sağla (bellekte tutulan parola her zaman hırsızlığa açıktır).
- **SYSKEY**'i güçlü bir parolayla etkinleştirip **SAM veritabanını şifrele** — kırma yazılımlarının SAM'i hedeflemesini zorlaştırır (şifreli parola, şifresizden çok daha zor kırılır).
- Parola veritabanı dosyalarını **şifrele** ve yalnızca sistem yöneticilerine erişilebilir yap.
- Parolaları **bcrypt, Argon2 veya PBKDF2** gibi güçlü hash algoritmalarıyla sakla.
- **Password salting** uygula (hash öncesi rastgele dize) — aynı parolaya farklı hash ürettirip **rainbow table / pre-computed** saldırıları etkisiz kılar.

---

## Protokol sertleştirme

- **Cleartext protokolleri** veya zayıf şifrelemeli protokolleri kullanma.
- Birçok sniffer, **LAN Manager (LM) ve NTLM** kimlik doğrulamasıyla başarılı olur; ağı etkilemeyeceğinden emin olduktan sonra **LM ve NTLM'i devre dışı bırak**.
- Sistemleri güncel tut: **yamasız sistemler** buffer overflow veya DoS saldırıları sırasında parola sıfırlayabilir.

---

## Erişim kontrolleri ve izleme

- **Account lockout** etkinleştir (belirli deneme sayısı, sayaç süresi, kilit süresi); çok sayıda başarısız girişte hesabı devre dışı bırak.
- **Geo-lock** ile farklı konum/IP'den girişi kısıtla.
- Ekranda parolayı **maskele** (shoulder-surfing'e karşı).
- Sunucu loglarını **brute-force** için izle (her başarısız girişte **HTTP 401** kaydı oluşur).
- **IDS/IPS** ile şüpheli giriş denemelerini gerçek zamanlı tespit/engelle.
- Sürekli **kullanıcı davranış analizi** ve blind-spot analizi yap.
- Web'de **sızmış parolaları** izle; kullanımdaysa gecikmeden değiştir.
- Bilgi güvenliği **denetimi (audit)** ile parola saldırılarını izle; kurumda periyodik parola denetimi yap.
- Bellekte parola saklayan veya diske yazan **şüpheli uygulamaları** kontrol et.
- **Otomatik parola sıfırlama** ve güvenli parola yönetimi uygula.

---

## Özet öncelikler

| Saldırı | En etkili savunma |
|---------|-------------------|
| Offline cracking / rainbow table | **Salting** + güçlü hash (bcrypt/Argon2/PBKDF2) |
| SAM hedefli kırma | **SYSKEY** ile SAM şifreleme |
| Brute-force / guessing | **Account lockout** + karmaşık parola + izleme (HTTP 401) |
| Sniffing (LM/NTLM) | Cleartext protokolleri kapatma, **LM/NTLM devre dışı** |
| Shoulder-surfing | Ekranda parola maskeleme |
