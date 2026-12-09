# OS Discovery Nedir

OS discovery (işletim sistemi tespiti / OS fingerprinting), hedef hostta **hangi işletim sisteminin ve hangi sürümünün** çalıştığını belirleme adımıdır. Saldırgan için bu bilgi kritiktir: zafiyetlerin, exploit'lerin ve sonraki aşamada kullanılacak araçların büyük kısmı işletim sistemine özeldir. Windows Server 2012 R2 ile Ubuntu 22.04'e aynı yaklaşımla saldırılmaz.

---

## Neden mümkün?

TCP/IP standartları (RFC'ler) bazı davranışları kesin olarak tanımlamaz ya da yoruma açık bırakır. Her işletim sistemi geliştiricisi bu boşlukları kendine göre doldurur. Sonuçta her işletim sisteminin TCP/IP yığını küçük ama ayırt edici farklılıklar gösterir:

- Varsayılan **TTL** değeri
- Varsayılan **TCP window** boyutu
- **TCP seçenekleri**nin (MSS, SACK, timestamp, window scale) sırası ve değerleri
- **IPID** üretme yöntemi (artan, rastgele, sıfır)
- **DF (Don't Fragment)** bitinin kullanımı
- Alışılmadık paketlere (flag'siz, geçersiz flag'li) verilen cevaplar

Bu farklılıkların bütünü, işletim sisteminin **parmak izini** (fingerprint) oluşturur.

---

## Banner grabbing

Banner grabbing, servislerin bağlantı sırasında kendiliğinden gönderdiği tanıtım mesajlarından (banner) servis ve işletim sistemi bilgisi çıkarma yöntemidir. İki türü vardır:

### Aktif banner grabbing

Hedefe özel olarak hazırlanmış paketler gönderilir ve gelen cevaplar bilinen işletim sistemi davranışlarıyla karşılaştırılır. Hedefle doğrudan iletişim kurulduğu için **tespit edilebilir**.

```bash
nc -nv 10.10.10.10 22                  # SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5
telnet 10.10.10.10 80                  # bağlandıktan sonra: HEAD / HTTP/1.0 + iki kez Enter
curl -I http://10.10.10.10             # Server: Microsoft-IIS/10.0
```

### Pasif banner grabbing

Hedefe hiçbir paket gönderilmez. Bunun yerine hedefin zaten ürettiği trafik veya bilgiler analiz edilir:

- **Ağ trafiğini dinleme (sniffing):** Ağdaki paketlerin TTL, window ve TCP seçenekleri incelenir (ör. **p0f** aracı).
- **Hata mesajları:** Web sunucularının hata sayfaları sunucu yazılımını ve sürümünü gösterebilir.
- **Sayfa uzantıları:** `.aspx` → IIS/Windows, `.php` → genellikle Apache/Linux gibi ipuçları.
- **Üçüncü taraf kaynaklar:** Netcraft, Shodan, Censys gibi servisler, internete açık sistemlerin banner bilgilerini zaten toplar.

```bash
sudo p0f -i eth0                       # pasif OS fingerprinting
```

---

## Yöntemlerin karşılaştırması

| | Aktif | Pasif |
|---|---|---|
| Hedefe paket gönderilir mi? | Evet | Hayır |
| Tespit edilme riski | Var | Çok düşük |
| Doğruluk | Yüksek | Trafiğe bağlı, daha düşük |
| Araç örnekleri | Nmap `-O`, nc, telnet, curl | p0f, Wireshark, Netcraft, Shodan |

---

## Özet

- OS discovery, TCP/IP yığınlarındaki **uygulama farklılıklarından** yararlanır: TTL, window boyutu, TCP seçenekleri, IPID, DF biti.
- **Aktif** banner grabbing hedefe paket gönderir ve tespit edilebilir. **Pasif** banner grabbing yalnızca mevcut trafiği ve bilgileri analiz eder.
- Banner, hata sayfaları ve dosya uzantıları bile işletim sistemi hakkında ipucu verir.
