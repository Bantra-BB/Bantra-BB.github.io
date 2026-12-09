# Servis ve Sürüm Tespiti

Bir portun açık olduğunu bilmek tek başına yetmez. Port numarası sadece hangi servisin çalıştığına dair bir **tahmindir**. Bir yönetici SSH'ı 2222'de, web sunucusunu 8443'te çalıştırabilir. Servis ve sürüm tespiti, açık portlarda **gerçekte hangi yazılımın, hangi sürümle** çalıştığını ortaya çıkarır. Zafiyet analizi doğrudan bu bilgiye dayanır: `Apache httpd` yerine `Apache httpd 2.4.49` bilgisi, belirli bir CVE ile eşleşmeyi mümkün kılar.

---

## Nmap nasıl tespit eder?

Port taraması tamamlandıktan sonra Nmap, açık portlara bağlanır ve şu adımları izler:

1. Servis bağlantı kurulduğunda kendiliğinden bir **banner** gönderiyorsa (FTP, SSH, SMTP gibi) onu okur.
2. Banner gelmezse, **`nmap-service-probes`** veritabanındaki servise özel test isteklerini (probe) sırayla gönderir. Örneğin bir HTTP `GET` isteği ya da bir RPC isteği.
3. Gelen cevapları veritabanındaki binlerce imzayla karşılaştırarak servis adını, ürünü, sürümü ve bazen işletim sistemini çıkarır.

Örnek çıktı:
```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.5 (Ubuntu Linux; protocol 2.0)
80/tcp   open  http    Apache httpd 2.4.41 ((Ubuntu))
3306/tcp open  mysql   MySQL 5.7.33
```

---

## Uygulama

```bash
nmap -sV 10.10.10.10
nmap -sV -p 21,22,80,443 10.10.10.10
nmap -sV --version-intensity 9 10.10.10.10     # en kapsamlı (0-9, varsayılan 7)
nmap -sV --version-light 10.10.10.10           # hızlı, sadece yaygın probe'lar (intensity 2)
nmap -sV --version-all 10.10.10.10             # tüm probe'lar (intensity 9)
nmap -sV --version-trace 10.10.10.10           # probe'ların ayrıntılı çıktısı (hata ayıklama)
nmap -A 10.10.10.10                            # -sV + -O + -sC + traceroute
```

**Intensity** değeri yükseldikçe daha fazla probe gönderilir. Sonuç daha kesin olur ama tarama yavaşlar ve daha fazla iz bırakır.

---

## Elle banner okuma

Nmap olmadan da birçok servis bağlanıldığında kendini tanıtır:

```bash
nc -nv 10.10.10.10 22                    # SSH banner'ı: SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5
nc -nv 10.10.10.10 21                    # FTP banner'ı
telnet 10.10.10.10 25                    # SMTP banner'ı
curl -I http://10.10.10.10               # HTTP yanıt başlıkları (Server: ...)
openssl s_client -connect 10.10.10.10:443    # TLS servisleri için
```

Banner grabbing'in OS tespitindeki rolü ve aktif/pasif türleri OS discovery bölümünde ayrıca işleniyor.

---

## Özet

- Port numarası sadece tahmindir. Gerçek servis ve sürüm, **banner** ve **probe** cevaplarından tespit edilir.
- Nmap'te `-sV`. Probe'lar `nmap-service-probes` veritabanından gelir.
- `--version-intensity 0-9` ile kapsam ayarlanır: `--version-light` (2), varsayılan (7), `--version-all` (9).
- `-A`, sürüm tespitini OS tespiti, varsayılan scriptler ve traceroute ile birleştirir.
- `nc`, `telnet` ve `curl -I` ile elle banner okunabilir.
