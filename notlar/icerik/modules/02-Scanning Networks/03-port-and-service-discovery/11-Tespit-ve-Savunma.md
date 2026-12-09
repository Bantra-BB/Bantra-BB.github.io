# Port ve Servis Keşfi — Tespit ve Savunma

Port taramasını tamamen engellemek mümkün değildir. İnternete servis veren her sistem, o servisin portunu açık tutmak zorundadır. Savunmanın amacı; açık port sayısını en aza indirmek, taramanın döndürdüğü bilgiyi azaltmak ve taramayı **erken tespit etmektir**.

---

## Tespit: tarama türlerinin izleri

| Tarama | Tipik iz |
|--------|----------|
| TCP Connect | Çok sayıda porta kısa sürede tamamlanıp hemen kapanan bağlantılar. Uygulama loglarında içeriksiz bağlantılar |
| SYN (half-open) | SYN/ACK'e ACK yerine RST ile cevap veren kaynak. Çok sayıda yarım kalmış bağlantı |
| FIN / NULL / Xmas | Normal trafikte görülmeyen flag kombinasyonları (flag'siz paket, FIN+PSH+URG) |
| ACK | Kayıtlı bir oturuma ait olmayan, farklı portlara gelen ACK'ler |
| IDLE | Hedefte zombie'den geliyormuş gibi görünen SYN'ler. Zombie tarafında beklenmedik SYN/ACK ve RST trafiği |
| UDP | Çok sayıda porta UDP paketi ve buna karşılık giden yoğun ICMP Port Unreachable mesajları |

**Wireshark filtreleri:**
```
tcp.flags == 0x000                              # NULL scan
tcp.flags == 0x001                              # FIN scan
tcp.flags == 0x029                              # Xmas scan (FIN+PSH+URG)
tcp.flags == 0x011                              # Maimon (FIN+ACK)
tcp.flags.syn == 1 && tcp.flags.ack == 0        # SYN'ler (yoğunsa SYN scan)
icmp.type == 3 && icmp.code == 3                # UDP scan'e verilen cevaplar
```

**Snort kuralı örnekleri:**
```
alert tcp any any -> $HOME_NET any (msg:"Xmas Scan"; flags:FPU; sid:1000010; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"NULL Scan"; flags:0; sid:1000011; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"FIN Scan"; flags:F; sid:1000012; rev:1;)
alert tcp any any -> $HOME_NET any (msg:"Olasi SYN Scan"; flags:S; detection_filter:track by_src, count 50, seconds 5; sid:1000013; rev:1;)
```

---

## Savunma önlemleri

**Saldırı yüzeyini küçült:**
- Kullanılmayan servisleri kapat ve gereksiz portları kapat. Taranamayacak en güvenli port, açık olmayan porttur.
- Yönetim servislerini (SSH, RDP, veritabanı portları) internete açma. VPN veya bastion host arkasına al.

**Firewall yapılandırması:**
- Varsayılan politika olarak **deny all** uygula. Yalnızca gerekli port ve kaynaklara izin ver.
- **Stateful** firewall kullan. Oturuma ait olmayan ACK, FIN ve alışılmadık flag'li paketler düşürülür.
- Geçersiz flag kombinasyonlarını (NULL, Xmas, SYN+FIN) doğrudan engelleyen kurallar ekle.
- Kapalı portlara gelen paketleri **reject** etmek yerine sessizce **drop** et. Tarama yavaşlar ve sonuçlar belirsizleşir.
- Kullanılmıyorsa **SCTP** ve diğer gereksiz protokolleri engelle.

**IDS/IPS ve izleme:**
- Port tarama desenlerini yakalayan IDS/IPS kuralları kullan (Snort, Suricata).
- Firewall loglarını SIEM'de korele et. Tek kaynaktan çok sayıda porta giden denemeleri tarama olarak işaretle.
- Kendi ağını düzenli olarak tara. Saldırgandan önce açık portları sen gör.

**Bilgi sızıntısını azalt:**
- Servis banner'larını gizle veya değiştir. Sürüm bilgisi döndürmesinler (detaylar OS discovery savunma notunda).
- Servisleri güncel tut. Sürüm tespit edilse bile eşleşen bir zafiyet olmasın.

**IDLE scan'e karşı:**
- Rastgele IPID üreten güncel işletim sistemleri kullan. Böylece ağdaki cihazlar zombie olarak kullanılamaz.
- Anti-spoofing (ingress filtering) uygula. İç ağ adresiyle dışarıdan gelen paketleri engelle.

---

## Özet

- Her tarama türünün kendine özgü bir izi vardır. Alışılmadık flag'ler, yarım kalan bağlantılar ve yoğun ICMP hataları başlıca işaretlerdir.
- Snort/Suricata kuralları, Wireshark filtreleri ve SIEM korelasyonu ile tespit edilir.
- Savunmanın temeli: gereksiz portları kapat, **deny all + stateful firewall**, geçersiz flag'leri engelle, **drop** et, banner'ları gizle, servisleri güncel tut.
