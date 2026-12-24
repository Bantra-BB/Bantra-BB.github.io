# LLMNR / NBT-NS Poisoning

## LLMNR / NBT-NS Nedir?

**LLMNR** (Link-Local Multicast Name Resolution) ve **NBT-NS** (NetBIOS Name Service), Windows işletim sistemlerinde aynı ağda (same link) bulunan hostlar için, **DNS'in çözemediği durumda devreye girip** yerel ağda name resolution işlemini yapan bileşenlerdir. Yani bir **yedek (fallback) name resolution mekanizmasıdır** ve Windows'ta **varsayılan olarak etkindir**.

| Servis | Port |
|--------|------|
| **LLMNR** | UDP **5355** |
| **NBT-NS** | UDP **137** |

**Çalışma mantığı:** DNS bir isim sorgusunu çözemediğinde, host yerel ağa "aradığım ada sahip bir host var mı?" şeklinde **kimlik doğrulamasız (unauthenticated) bir UDP broadcast** atar. Aradığı host bu isteğe yanıt verince bağlantı kurulur. Zafiyetin kaynağı tam da budur: süreç hem **kimlik doğrulamasız** hem de **broadcast** olduğundan, yanıtın gerçekten doğru host'tan gelip gelmediği doğrulanmaz.

---

## Saldırının İşleyişi

UDP broadcast'i kimlik doğrulamasız yapıldığı için, ağı **pasif şekilde dinleyen** saldırgan broadcast'i yakalar ve **hedef host gibi davranarak** bağlantıyı kabul eder. Ardından **Responder** (veya Metasploit) gibi araçlarla isteği bir **rogue (sahte) sunucuya** yönlendirip kimlik doğrulama sürecini başlatır. Kimlik doğrulama sırasında kurban, kimliğini kanıtlamak için **NTLMv2 hash'ini** bu rogue sunucuya gönderir; böylece saldırgan hash'i ele geçirir.

Yakalanan NTLMv2 hash'i **diske kaydedilir** ve **offline** olarak **hashcat** ya da **John the Ripper** ile kırılır. Kırıldığında elde edilen kimlik bilgileriyle meşru host sistemine giriş yapılır.

Bu saldırı genellikle **NTLM Relay saldırısının ilk adımı** olarak uygulanır: hash alındıktan sonra saldırgan ya onu **offline kırar**, ya da **başka bir hedefe relay eder**. Relay senaryosunda hash'in kırılması şart değildir — doğrudan iletilir (bu yüzden savunmada **SMB signing** öne çıkar).

### Örnek akış (`\\DtaServr`)

1. Kullanıcı `\\DataServer`'a bağlanmak ister ama yanlışlıkla **`\\DtaServr`** yazar.
2. Gerçek `\\DataServer`, "`\\DtaServr` adında bir host tanımıyorum" yanıtını döner.
3. Kullanıcı ağa bir **LLMNR/NBT-NS broadcast'i** atar: "`\\DtaServr`'ı bilen var mı?"
4. **Saldırgan** "o host benim" der, kullanıcının **NTLMv2 hash'ini kabul eder** ve ardından bir hata mesajı (error) döner.

> **Responder:** Bir LLMNR/NBT-NS/mDNS poisoner'ıdır. **Varsayılan olarak yalnızca File Server Service (SMB) isteğine** yanıt verir ve hedefin OS sürümünü, IP'sini, kullanıcı adını ve NTLMv2 hash'ini toplar.

---

## Savunma

### Önleme

- **LLMNR ve NBT-NS servislerini kapat** (en etkili yol):
  - **LLMNR** → Local Group Policy Editor → Computer Configuration → Administrative Templates → Network → DNS Client → **"Turn off multicast name resolution" = Enabled**
  - **NBT-NS** → Adaptör → TCP/IPv4 → Advanced → **WINS** → **"Disable NetBIOS over TCP/IP"**
- **SMB signing** uygula → relay saldırısını önler.
- Kritik servisler için **statik DNS kayıtları** kullan (cihazlar LLMNR/NBT-NS yerine DNS kullanır).
- **Network segmentation** ile poisoning'in etkisini sınırla.
- **NAC** ile yetkisiz cihazların ağa katılmasını engelle.
- Uzaktan erişimde **VPN** kullan; host-based güvenlik araçlarıyla LLMNR/NBT-NS/mDNS trafiğini kontrol et.
- Ağ cihazlarında **packet filtering** ile LLMNR/NBT-NS trafiğini çevrede blokla.

### Tespit / İzleme

- İzlenecek portlar: **UDP 5355 (LLMNR)** ve **137 (NBT-NS)**.
- **Event ID 4697 ve 7045** → relay saldırı göstergesi olabilir.
- `HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Windows NT\DNSClient` altındaki **DWORD registry** değişikliklerini izle.
- **IDS/IPS** ile şüpheli trafiği tespit/engelle; bir **LLMNR/NBT-NS spoofing izleme aracı** konuşlandır.
- Düzenli güvenlik denetimleri yap.
- **Tespit araçları:** Vindicate, Respounder, got-responded.
