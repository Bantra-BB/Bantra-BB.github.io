# IDLE / IPID Scan

IDLE scan, hedefe **kendi IP adresinden tek bir paket bile göndermeden** port taraması yapmayı sağlayan tekniktir. Tarama, ağda boşta duran üçüncü bir host (**zombie**) üzerinden yürütülür ve hedefin loglarında saldırganın değil, zombie'nin IP adresi görünür. CEH'teki en gizli tarama tekniği budur.

---

## Temel kavram: IPID

Her IP paketinin başlığında **IP Identification (IPID)** adında 16 bitlik bir alan vardır. Bu alan, parçalanmış (fragmented) paketlerin hedefte yeniden birleştirilmesi için kullanılır.

Bazı işletim sistemleri, gönderdikleri **her paket için IPID değerini 1 artırır**. Bu davranış, bir hostun belirli bir zaman aralığında kaç paket gönderdiğini dışarıdan ölçmeyi mümkün kılar: IPID'ye iki kez bakılır, aradaki fark kaç paket gönderildiğini gösterir.

Tarama bu bilgiye ve TCP'nin iki temel kuralına dayanır:

- **Beklenmedik bir SYN/ACK** alan host **RST** ile cevap verir (ve IPID'si 1 artar).
- **Beklenmedik bir RST** alan host hiçbir şey yapmaz (IPID değişmez).

---

## Zombie seçimi

Zombie'nin iki özelliği olmalıdır:

1. **Boşta (idle) olmalı:** Tarama sırasında başka trafik üretmemeli. Aksi halde IPID başka nedenlerle de artar ve sonuç bozulur.
2. **IPID'yi tahmin edilebilir şekilde artırmalı:** Her pakette +1. Modern Linux ve güncel Windows sürümleri IPID'yi rastgele ürettiği için zombie olamaz. Yazıcılar, eski cihazlar ve bazı gömülü sistemler iyi adaylardır.

Zombie adayını kontrol etmek için:
```bash
nmap -O -v 10.10.10.50                          # çıktıda "IP ID Sequence Generation: Incremental" aranır
nmap --script ipidseq 10.10.10.50
hping3 -S -r -p 80 10.10.10.50                  # -r: IPID artışını göreceli gösterir, sürekli +1 görülmeli
```

---

## Adım adım IDLE scan

**Adım 1 — Zombie'nin IPID'sini öğren:**
```
Saldırgan  ---- SYN/ACK ---->  Zombie
Saldırgan  <--- RST (IPID=X) -- Zombie
```

**Adım 2 — Zombie'nin IP'siyle hedefe sahte SYN gönder:**
```
Saldırgan  ---- SYN (kaynak IP = Zombie) ---->  Hedef
```

Bu noktada iki ihtimal var:

- **Port açıksa:** Hedef, SYN/ACK'i zombie'ye gönderir. Zombie bu beklenmedik SYN/ACK'e RST ile cevap verir → zombie'nin IPID'si **X+1** olur.
- **Port kapalıysa:** Hedef, RST'yi zombie'ye gönderir. Zombie beklenmedik RST'yi görmezden gelir → IPID **X** olarak kalır.

**Adım 3 — Zombie'nin IPID'sini tekrar öğren:**
```
Saldırgan  ---- SYN/ACK ---->  Zombie
Saldırgan  <--- RST (IPID=?) -- Zombie
```

| Yeni IPID | Yorum |
|-----------|-------|
| **X+2** | Port **açık** (zombie bir RST'yi hedefe, bir RST'yi de saldırgana gönderdi) |
| **X+1** | Port **kapalı veya filtreli** (zombie sadece saldırgana cevap verdi) |
| X+2'den büyük | Zombie boşta değil, sonuç güvenilmez |

---

## Uygulama

**Nmap:**
```bash
sudo nmap -Pn -sI 10.10.10.50 10.10.10.10          # zombie: 10.10.10.50, hedef: 10.10.10.10
sudo nmap -Pn -sI 10.10.10.50:80 10.10.10.10       # zombie ile iletişimde 80 portunu kullan
```

> **Not:** `-Pn` önemlidir. Aksi halde Nmap hedefe kendi IP'sinden ping atar ve taramanın gizliliği bozulur.

---

## Avantaj ve dezavantajları

| Avantaj | Dezavantaj |
|---------|-----------|
| Hedefe saldırganın IP'sinden **hiç paket gitmez** | Uygun (boşta ve IPID'si artan) zombie bulmak zordur |
| Hedef loglarında **zombie** görünür | Yavaştır, her port için birden fazla adım gerekir |
| Zombie ile hedef arasındaki **güven ilişkilerini** ortaya çıkarabilir (zombie'nin erişebildiği portlar görünür) | Kapalı ve filtreli portları ayırt edemez (closed\|filtered) |

---

## Özet

- Tarama, IPID'si tahmin edilebilir şekilde artan, boşta duran bir **zombie** üzerinden yapılır.
- Saldırgan, zombie'nin IP'siyle hedefe SYN gönderir ve zombie'nin IPID artışını ölçer.
- IPID **+2** → port açık, **+1** → kapalı veya filtreli.
- Nmap'te `-sI <zombie>`, `-Pn` ile birlikte. Saldırganın IP'si hedefte hiç görünmez.
