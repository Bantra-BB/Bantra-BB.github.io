# Passive Online Saldırılar

Passive online saldırılar, saldırganın sistemi değiştirmeden ve iletişime girmeden, kanaldaki veriyi **sessizce dinleyip/kaydederek** kimlik bilgisi ele geçirdiği saldırı ailesidir. Active online'ın tersine saldırgan "konuşmaz", dinler; bu yüzden kurban çoğu zaman farkına varmaz.

---

## Wire Sniffing (Packet Sniffing)

Packet sniffing, hacker'ın **transit halindeki kimlik bilgilerini** internet paketlerini yakalayarak ele geçirdiği bir wire sniffing / wiretapping biçimidir. Saldırgan bu yolla email, web siteleri, **SMB, FTP, rlogin oturumları veya SQL** gibi uygulamaların parolalarına ulaşabilir. Sniffer'lar arka planda çalıştığı için kurban dinlendiğinin farkında olmaz.

Sniffer'lar paketleri **data link layer'da** toplar; bu sayede sniffer programını çalıştıran makinenin bağlı olduğu **LAN'daki tüm paketleri** yakalayabilir. Bu yöntem, hub kullanan ağlarda (yayın ortamı) kolaydır; switch'li ağlarda uygulaması daha zor ve hesaplama açısından karmaşıktır.

---

## Man-in-the-Middle (MITM) ve Replay Saldırıları

### MITM

İki taraf haberleşirken, üçüncü bir tarafın **iletişimi taraflardan habersiz araya girerek** dinlemesi ve sonra iletmesidir. Bunu yapmak için "ortadaki adam"ın bağlantının **iki ucundan da eş zamanlı sniff** etmesi gerekir. Saldırgan kurban ile sunucu arasındaki iletişim kanalına erişip bilgi çıkarır. Özellikle **telnet ve kablosuz** teknolojilerde görülür. TCP sequence number'lar ve iletişim hızı nedeniyle uygulaması kolay değildir; trafiği geçersiz kılarak (invalidate) bazen bozulabilir.

### Replay

Paketler ve **kimlik doğrulama token'ları** bir sniffer ile yakalanır. İlgili bilgi çıkarıldıktan sonra token'lar **tekrar ağa konur (replay edilir)** ve erişim sağlanır. Saldırgan bunu, banka işlemleri gibi veri transferlerini tekrarlamak ve/veya değiştirmek (örn. para yatırma/transfer) için kullanır.

---

## Özet

| Saldırı | Ne yapar | Ortam |
|---------|----------|-------|
| **Wire Sniffing** | Transit paketlerden credential yakalar | Data link layer; hub'da kolay |
| **MITM** | İki taraf arasına girip dinler + iletir | Telnet, kablosuz; iki uçtan sniff şart |
| **Replay** | Yakalanan token'ları tekrar gönderir | Banka işlemleri vb. |

> **Kilit nokta:** Passive online saldırılar hedefle iletişim kurmaz; bu yüzden loglanma/kilitlenme riski düşüktür ve tespiti zordur. Savunma: şifreli protokoller (cleartext protokollerden kaçınma), SMB signing, ağ segmentasyonu ve anti-replay için zaman damgası/nonce kullanımı.
