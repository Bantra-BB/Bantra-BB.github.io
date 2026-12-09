# IP Address Decoy

IP address decoy, tarama sırasında gerçek tarayıcının IP adresini **çok sayıda sahte (decoy) kaynak adresin** arasına gizleme tekniğidir. Hedef ve IDS, tarama paketlerinin aynı anda birçok farklı IP'den geliyormuş gibi görür ve gerçek kaynağı ayırt edemez.

---

## Fikir

Nmap, her tarama paketini hem gerçek IP'den hem de belirtilen decoy adreslerden gönderilmiş gibi üretir. Hedefin loglarında onlarca kaynak IP görünür; bunlardan biri gerçek tarayıcıdır ama hangisi olduğu belli değildir. Bu, kaynağı gizlemez (gerçek IP paketlerin içindedir) ama **kalabalık içinde saklar** ve iz sürmeyi zorlaştırır.

Decoy adreslerin **ayakta** olması önemlidir. Kapalı adresler kullanılırsa hedefte SYN flood etkisi oluşabilir ve decoy'lar kolayca elenir.

---

## Nmap

```bash
sudo nmap -D 10.10.10.5,10.10.10.8,ME,10.10.10.9 10.10.10.10   # ME = gerçek IP'nin sıradaki yeri
sudo nmap -D RND:10 10.10.10.10                                # 10 rastgele decoy üret
```

---

## Decoy ile spoofing farkı

| | IP Decoy (`-D`) | IP Spoofing (`-S`) |
|---|---|---|
| Gerçek IP | Paketlerin içinde **vardır**, sahtelerle karışıktır | Hiç kullanılmaz |
| Cevapları alabilir mi? | Evet, gerçek IP cevap alır | Hayır, cevaplar sahte IP'ye gider |
| Amaç | Gerçek kaynağı **gizlemek** | Kaynağı tamamen **başkası göstermek** |

---

## Tespit ve savunma

- **IDS/IPS ve SIEM korelasyonu:** Aynı zaman diliminde birçok IP'den gelen eşzamanlı, aynı desenli taramalar decoy kullanımına işaret eder.
- Decoy'ların çoğu ulaşılamaz veya tutarsız TTL/round-trip değerleri gösterebilir; gelişmiş analiz gerçek kaynağı daraltabilir.
- Anti-spoofing (ingress filtering) ile ağ dışından gelen, iç ağ adresli sahte kaynaklar engellenir.
