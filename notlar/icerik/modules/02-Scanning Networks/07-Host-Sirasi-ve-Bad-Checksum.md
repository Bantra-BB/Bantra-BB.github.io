# Host Sırası ve Bad Checksum

Bu notta iki küçük ama sınavda adı geçen atlatma seçeneği var: taranacak hostların **sırasını rastgeleleştirmek** ve kasıtlı olarak **hatalı checksum** göndermek. İkisi de ana teknikler kadar güçlü değildir ama IDS/firewall davranışını anlamak ve tespiti zorlaştırmak için kullanılır.

---

## Randomizing Host Order (Host sırasını karıştırma)

Varsayılan olarak Nmap bir IP aralığını **sıralı** tarar: `.1`, `.2`, `.3`… Birçok IDS kuralı tam da bu sıralı deseni ("ardışık IP'lere tarama") arar. Hedef sırasını rastgeleleştirmek bu desen tanımayı bozar.

```bash
sudo nmap --randomize-hosts 10.10.10.0/24
```

Zamanlamayı yavaşlatmak (`-T0`, `-T1`) ve araya gecikme koymak (`--scan-delay`) ile birleştiğinde, eşik tabanlı IDS kurallarının altında kalmak kolaylaşır.

---

## Sending Bad Checksums (Hatalı checksum gönderme)

Her TCP/UDP paketinde, verinin bozulmadığını doğrulayan bir **checksum** alanı vardır. Nmap bilerek **yanlış** checksum'lı paketler gönderebilir.

Mantık şudur:
- **Düzgün çalışan bir host veya firewall** hatalı checksum'lı paketi düşürür → cevap gelmez.
- Bazı **yanlış yapılandırılmış cihazlar** checksum'ı doğrulamadan cevap verir → bu, arada böyle bir cihazın (ör. bir IPS veya proxy) olduğunu ele verir.

Yani bad checksum, bir atlatmadan çok bir **keşif/doğrulama** aracıdır: hangi cihazın checksum'ı denetlemediğini ortaya çıkarır.

```bash
sudo nmap --badsum 10.10.10.10
```

---

## Tespit ve savunma

- IDS'in yalnızca sıralı tarama desenine değil, **kaynak başına toplam bağlantı/port eşiğine** de bakması gerekir; böylece host sırası karıştırılsa da tarama yakalanır.
- Ağ cihazlarının ve güvenlik sistemlerinin **checksum doğrulaması yapması** sağlanmalı; hatalı checksum'lı paketler sessizce düşürülmeli.
- Yavaş ve dağıtık taramaları yakalamak için uzun zaman pencereli korelasyon (SIEM) kullanılmalı.
