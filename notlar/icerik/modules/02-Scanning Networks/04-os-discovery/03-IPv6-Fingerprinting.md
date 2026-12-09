# IPv6 Fingerprinting

IPv6 fingerprinting, işletim sistemi tespitinin **IPv6 üzerinden** yapılmasıdır. Mantık IPv4'teki ile aynıdır: hedefe probe'lar gönderilir ve TCP/IP yığınının cevaplarındaki farklılıklardan işletim sistemi çıkarılır. Ancak IPv6 başlığı IPv4'ten farklı olduğu için incelenen alanlar ve kullanılan probe'lar da farklıdır.

---

## IPv4'ten farkları

| IPv4'te incelenen | IPv6'daki durum |
|-------------------|-----------------|
| TTL | Yerini **Hop Limit** alanı alır. Aynı mantıkla çalışır (her router 1 azaltır) |
| IPID | IPv6 temel başlığında yoktur. Sadece fragmentation extension header'ında bulunur |
| DF biti | Yoktur. IPv6'da router'lar paketi parçalamaz, parçalama sadece kaynakta yapılır |
| — | Yeni alanlar: **Flow Label**, **Traffic Class**, **extension header**'ların işlenme biçimi |

**Hop Limit**, IPv4'teki TTL gibi yorumlanabilir: 64 → Linux/Unix, 128 → Windows, 255 → ağ cihazları.

---

## Nmap ile IPv6 OS tespiti

Nmap, IPv6 için ayrı bir OS tespit motoru kullanır. Bu motor hedefe **18'e kadar probe** gönderir. Probe'lar arasında farklı TCP paketleri, ICMPv6 Echo istekleri ve Neighbor Solicitation mesajları bulunur. Cevaplardan çıkarılan özellikler, kesin imza eşleştirmesi yerine **makine öğrenmesi tabanlı** bir sınıflandırıcıyla değerlendirilir. Bu sayede veritabanında birebir karşılığı olmayan sistemler için de en yakın tahmin yapılabilir.

```bash
sudo nmap -6 -O 2001:db8::10
sudo nmap -6 -O fe80::a00:27ff:fe12:3456%eth0
sudo nmap -6 -A 2001:db8::10
```

Önce hedefin IPv6 adresinin bilinmesi gerekir. Yerel ağda adres bulma yöntemleri (ff02::1 multicast ping, NDP) port ve servis keşfi bölümündeki IPv6 notunda işleniyor.

---

## Adres yapısından ipucu çıkarma

IPv6 adresinin kendisi de bilgi verebilir:

- **EUI-64 adresleri:** Arayüz kimliği MAC adresinden türetilir. Ortasında `ff:fe` bulunur (ör. `fe80::a00:27ff:fe12:3456`). MAC'in ilk yarısı (OUI) üreticiyi gösterir. Yukarıdaki örnekte `08:00:27` VirtualBox'a aittir.
- **Rastgele arayüz kimlikleri:** Windows ve modern Linux/macOS, gizlilik uzantıları (privacy extensions) nedeniyle rastgele adresler üretir. Rastgele adres, en azından EUI-64 kullanan eski bir sistem olmadığına işaret eder.

---

## Özet

- IPv6 fingerprinting, IPv4'teki mantığı IPv6 başlık alanlarına uygular. TTL'in yerini **Hop Limit** alır.
- IPv6 başlığında IPID ve DF biti yoktur. **Flow Label**, **Traffic Class** ve extension header davranışları incelenir.
- Nmap'te `-6 -O`. Motor 18'e kadar probe gönderir ve makine öğrenmesiyle sınıflandırır.
- **EUI-64** adresler MAC adresini, dolayısıyla üreticiyi açığa çıkarır.
