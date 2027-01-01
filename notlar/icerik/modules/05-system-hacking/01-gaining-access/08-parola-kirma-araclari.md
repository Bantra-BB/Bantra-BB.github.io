# Parola Kırma ve Kurtarma Araçları

Parola kurtarma/kırma araçları, saldırganın karmaşık parolaları kırmasına, güçlü şifreleme anahtarlarını kurtarmasına ve belgeleri açmasına olanak tanır. Araçları **işlevlerine göre** gruplamak en sağlıklısıdır: hash çıkaran araçlar, hash kıran araçlar ve dağıtık/kurtarma paketleri.

---

## 1) Hash çıkarma (extraction) araçları

Kırmadan önce hedefteki hash'i elde etmeye yarar (yönetici yetkisi ister):

- **pwdump7** — NT'nin SAM veritabanından parola hash'lerini (OWF) döker; binary SAM ve SYSTEM dosyalarını okuyup hash'leri çıkarır, offline çalışabilir. Çıktı: `Username : User ID : LM Hash : NTLM Hash`.
- **Mimikatz** — LSASS bellek alanından plaintext parola, NTLM hash ve Kerberos bileti çeker; Pass-the-Hash ve Pass-the-Ticket için de kullanılır.
- **DSInternals, hashcat, PyCrack** — hash elde etme/işleme için ek araçlar.

---

## 2) Hash kırma (cracking) araçları

- **Hashcat** — GPU ağırlıklı, çok hızlı; mod numarası algoritmayı belirtir (ör. NTLM, sha512crypt), saldırı tipi `-a` ile (0 dictionary, 1 combinator, 3 mask). Büyük/hızlı saldırılar için tercih edilir.
- **John the Ripper** — CPU ağırlıklı, esnek; single/wordlist/incremental modları, `--rules` ile rule-based saldırı, `*2john` yardımcılarıyla şifreli dosyalardan hash çıkarma.
- **Hydra / Medusa** — online (active) brute-force: canlı servislere (SSH, FTP, RDP, HTTP login) karşı parola dener.

---

## 3) Rainbow table ve dağıtık kurtarma araçları

- **RainbowCrack** — time-memory trade-off ile hash kırar; tablo üretimi için `rtgen` kullanılır (Windows 10'a kadar destek).
- **Elcomsoft Distributed Password Recovery** — karmaşık parolaları kırar, güçlü şifreleme anahtarlarını kurtarır ve belgeleri açar; production ortamında dağıtık çalışır. Dictionary, mask, hybrid gibi saldırı tiplerini destekler.
- **Exterro Password Recovery Toolkit (PRTK)** — Distributed Network Attack (DNA) yetenekli; ağdaki makinelerin atıl gücüyle parola korumalı dosyaları çözer.

---

## Özet eşleştirme

| İhtiyaç | Araç |
|---------|------|
| SAM/LSASS'tan hash çıkarma | pwdump7, Mimikatz, DSInternals |
| Offline hash kırma (GPU) | Hashcat |
| Offline hash kırma (CPU, esnek) | John the Ripper |
| Online servis brute-force | Hydra, Medusa |
| Rainbow table ile kırma | RainbowCrack (+ rtgen) |
| Dağıtık / belge parola kurtarma | Elcomsoft DPR, Exterro PRTK |

> **Not:** Hash çıkarma araçları (Mimikatz/pwdump7) çoğunlukla hedefte **administrator yetkisi** gerektirir; kırma araçları (hashcat/John) ise hash elde edildikten sonra **offline** çalışır ve hedefe paket göndermez.
