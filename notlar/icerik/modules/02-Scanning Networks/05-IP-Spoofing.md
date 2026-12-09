# IP Address Spoofing

IP address spoofing, tarama paketlerinin **kaynak IP adresinin tamamen sahte** bir değerle değiştirilmesidir. Hedef, paketin başka birinden geldiğini sanır. Decoy'dan farkı, burada saldırganın gerçek IP'sinin hiç kullanılmamasıdır; bu yüzden hedefin cevapları saldırgana değil, sahte adrese gider.

---

## Fikir ve temel kısıtı

Kaynak IP sahte olduğu için hedefin göndereceği SYN/ACK, RST gibi cevaplar sahte adrese ulaşır. Saldırgan bu cevapları **doğrudan göremez**. Bu da spoofing'in en büyük sınırıdır: TCP gibi cevaba dayalı taramalarda sonuç toplanamaz.

Spoofing bu nedenle şu durumlarda anlamlıdır:
- Cevabın gerekmediği ya da **başka bir yoldan gözlemlendiği** senaryolarda (ör. IDLE/IPID scan, cevapları zombie üzerinden dolaylı okur).
- Yalnızca hedefi "dürtmenin" amaçlandığı, cevabın önemli olmadığı durumlarda.

Tek yönlü (connectionless) ya da dolaylı gözlem teknikleriyle birleştiğinde işe yarar; tek başına standart TCP taraması için uygun değildir.

---

## Nmap

```bash
sudo nmap -S 10.10.10.99 -e eth0 10.10.10.10    # kaynak IP'yi 10.10.10.99 göster
```

`-S` sahte kaynak adresi, `-e` kullanılacak arayüzü belirtir.

---

## Spoofing tespiti (savunma tarafı)

CEH, sahte kaynaklı paketleri ayırt etmek için savunan tarafın bakabileceği üç ipucundan bahseder:

- **TTL analizi:** Gelen paketin TTL değeri, o kaynak IP'ye normalde olan hop mesafesiyle tutarsızsa paket sahte olabilir.
- **IPID analizi:** Kaynaktan geldiği iddia edilen paketlerin IPID sırası, o hostun gerçek IPID davranışıyla uyuşmuyorsa şüphelidir.
- **TCP akış kontrolü (flow control):** Spoof yapan saldırgan gerçek pencere boyutlarını ve ACK'leri göremediği için, akış kontrolüne uymayan paketler sahteliğe işaret eder.

---

## Savunma önlemleri

- **Ingress ve egress filtreleme:** Ağ dışından gelip kaynak adresi iç ağa ait görünen paketleri (ve tersini) engelle. Bu, spoofing'e karşı en etkili önlemdir.
- **Router'da anti-spoofing kuralları** (örn. uRPF — Unicast Reverse Path Forwarding) kullan.
- Gerekmedikçe doğrudan güven ilişkilerine (IP tabanlı kimlik doğrulama) dayanma.
