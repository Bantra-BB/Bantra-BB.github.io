# TCP Flagleri ve 3-Way Handshake

Port taramalarının neredeyse tamamı tek bir fikre dayanır: hedefe belirli **TCP flag** kombinasyonlarıyla paket göndermek ve hedefin bu paketlere nasıl cevap verdiğine bakarak portun durumunu çıkarmak. Bu yüzden SYN scan, Xmas scan, ACK scan gibi tekniklerin hepsini anlamanın ön koşulu, TCP'nin flag'leri ve bağlantı kurma sürecidir.

---

## TCP flagleri

TCP başlığında (header) her biri 1 bit olan kontrol alanları bulunur. Bir flag'in değeri `1` ise o flag "set edilmiş" demektir. CEH'in odaklandığı altı temel flag:

| Flag | Açılımı | Görevi |
|------|---------|--------|
| **SYN** | Synchronize | Bağlantı başlatır, sequence numarasını senkronize eder |
| **ACK** | Acknowledgement | Gelen paketin alındığını onaylar |
| **PSH** | Push | Verinin tamponda bekletilmeden hemen uygulamaya iletilmesini ister |
| **URG** | Urgent | Paketteki verinin acil olduğunu ve öncelikli işlenmesi gerektiğini belirtir |
| **FIN** | Finish | Gönderecek veri kalmadığını bildirir, bağlantıyı düzgün şekilde kapatır |
| **RST** | Reset | Bağlantıyı anında keser; hatalı ya da beklenmeyen pakete verilen cevaptır |

Başlıkta ayrıca tıkanıklık bildirimi için kullanılan **ECE** ve **CWR** flagleri de vardır, ancak tarama tekniklerinde asıl rolü yukarıdaki altı flag oynar.

---

## 3-Way Handshake — bağlantının kurulması

TCP bağlantı odaklı (connection-oriented) bir protokoldür: veri gönderilmeden önce iki taraf üç adımlı bir el sıkışma yapar.

```
İstemci                                   Sunucu
   |  ---------- SYN (seq=x) ----------->   |   1. Bağlantı isteği
   |  <---- SYN/ACK (seq=y, ack=x+1) -----  |   2. İsteği kabul + kendi SYN'i
   |  ---------- ACK (ack=y+1) ---------->  |   3. Onay — bağlantı kuruldu
   |  <========== veri akışı ===========>   |
```

1. **SYN:** İstemci, rastgele bir başlangıç sequence numarası (`x`) ile SYN paketi gönderir.
2. **SYN/ACK:** Port açıksa sunucu hem isteği onaylar (`ack=x+1`) hem de kendi sequence numarasını (`y`) gönderir.
3. **ACK:** İstemci sunucunun numarasını onaylar (`ack=y+1`). Bağlantı **ESTABLISHED** durumuna geçer.

> **Kritik nokta:** Port açık değilse 2. adımda SYN/ACK yerine **RST/ACK** döner. Taramaların temeli budur: SYN gönder, gelen cevaba bak.

---

## Bağlantının sonlandırılması

Bağlantı iki şekilde kapanabilir:

**Düzgün kapanış (FIN):** Her iki taraf da kendi yönünü ayrı ayrı kapatır.

```
İstemci  ---- FIN ---->  Sunucu
İstemci  <--- ACK -----  Sunucu
İstemci  <--- FIN -----  Sunucu
İstemci  ---- ACK ---->  Sunucu
```

**Ani kapanış (RST):** Taraflardan biri RST gönderir ve bağlantı karşı taraftan onay beklenmeden anında düşer. Stealth SYN scan, handshake'i tamamlamamak için tam olarak bunu kullanır: SYN/ACK geldikten sonra ACK yerine RST gönderir.

---

## Cevaplar port durumunu nasıl gösterir?

Tarama tekniklerinin hepsi, aşağıdaki cevap mantığının farklı kombinasyonlarıdır:

| Gönderilen | Cevap | Yorum |
|------------|-------|-------|
| SYN | SYN/ACK | Port **açık** |
| SYN | RST/ACK | Port **kapalı** |
| SYN | Cevap yok / ICMP unreachable | Port **filtreli** (firewall) |
| FIN, NULL veya Xmas (FIN+PSH+URG) | Cevap yok | Port **açık veya filtreli** |
| FIN, NULL veya Xmas | RST | Port **kapalı** |
| ACK | RST | Port **filtresiz** (stateful firewall yok) |
| ACK | Cevap yok / ICMP unreachable | Port **filtreli** |

FIN/NULL/Xmas satırlarının mantığı **RFC 793**'ten gelir: kapalı bir port, SYN içermeyen beklenmedik bir pakete RST ile cevap vermelidir; açık port ise böyle bir paketi sessizce düşürür. Windows bu kurala uymayıp her durumda RST döndüğü için bu taramalar Windows hedeflerde güvenilir sonuç vermez. Bu tekniklerin detayları port ve servis keşfi bölümünde işleniyor.

---

## UDP'de durum farklı

UDP bağlantısız (connectionless) bir protokoldür; handshake, flag veya onay mekanizması yoktur. Bu yüzden UDP taramasında cevap mantığı farklıdır:

| Gönderilen | Cevap | Yorum |
|------------|-------|-------|
| UDP paketi | UDP cevabı | Port **açık** |
| UDP paketi | ICMP Port Unreachable (Type 3, Code 3) | Port **kapalı** |
| UDP paketi | Cevap yok | Port **açık veya filtreli** |

Cevap gelmemesi hem "açık" hem "filtreli" anlamına gelebildiği için UDP taramaları yavaş ve belirsizdir.

---

## Lab'da gözlemle

Handshake'i kendi gözünle görmek için bir terminalde trafiği dinle, diğerinde bağlantı kur:

```bash
sudo tcpdump -i eth0 -n 'tcp[tcpflags] & (tcp-syn|tcp-fin|tcp-rst) != 0' and host 10.10.10.10
```

```bash
nc -vz 10.10.10.10 80      # açık port: SYN → SYN/ACK → ACK
nc -vz 10.10.10.10 81      # kapalı port: SYN → RST/ACK
```

Wireshark'ta faydalı filtreler:

```
tcp.flags.syn == 1 && tcp.flags.ack == 0     # sadece SYN (bağlantı istekleri / SYN scan)
tcp.flags.syn == 1 && tcp.flags.ack == 1     # SYN/ACK (açık port cevapları)
tcp.flags.reset == 1                         # RST paketleri
tcp.flags == 0x029                           # Xmas (FIN+PSH+URG)
```

---

## Özet

- Altı temel TCP flag'i: **SYN, ACK, PSH, URG, FIN, RST**.
- Bağlantı **SYN → SYN/ACK → ACK** ile kurulur, **FIN** ile düzgün ya da **RST** ile ani şekilde kapanır.
- Açık port SYN'e **SYN/ACK**, kapalı port **RST** ile cevap verir. Bütün port tarama teknikleri bu davranışın üzerine kuruludur.
- UDP'de kapalı port **ICMP Port Unreachable** döner. Cevap gelmemesi belirsizdir.

---

Devamı:
- [Network Scanning Nedir](00-Nedir.md)
- [Tarama Araçları](02-Tarama-Araclari.md)
