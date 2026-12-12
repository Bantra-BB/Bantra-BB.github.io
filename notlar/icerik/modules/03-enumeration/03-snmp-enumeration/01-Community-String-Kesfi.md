# Community String Keşfi

SNMPv1 ve v2c'de agent'a sorgu gönderebilmek için doğru **community string**'i bilmek gerekir. Yanlış community string ile gönderilen sorgulara agent hiç cevap vermez. Bu yüzden SNMP enumeration'ın ilk ve en kritik adımı community string'i bulmaktır. Bunun üç yolu vardır: varsayılan değerleri denemek, sözlük saldırısı yapmak ve ağ trafiğini dinlemek.

---

## Önce: SNMP açık mı?

SNMP UDP üzerinde çalıştığı için TCP taramasında görünmez. Ayrı bir UDP taraması gerekir:

```bash
sudo nmap -sU -p 161 10.10.10.0/24 --open
sudo nmap -sU -sV -p 161 10.10.10.10
```

UDP'de cevap gelmemesi "open|filtered" sonucunu verir. Port durumu belirsiz kalırsa doğrudan bir community string denemesi yapmak en kesin testtir: cevap gelirse hem port açıktır hem de community string doğrudur.

---

## 1. Varsayılan değerleri denemek

İlk denenecek değerler her zaman aynıdır:

```bash
snmpwalk -v2c -c public 10.10.10.10 system
snmpwalk -v2c -c private 10.10.10.10 system
snmpwalk -v1 -c public 10.10.10.10 system
```

`system` ağacı (`1.3.6.1.2.1.1`) küçük olduğu için hızlı bir doğrulama sağlar. Cevap olarak cihazın açıklaması, adı ve uptime'ı dönerse community string doğrudur. `Timeout: No Response` mesajı ise ya community string'in yanlış ya da portun kapalı/filtreli olduğunu gösterir.

Diğer sık rastlanan varsayılan veya zayıf değerler: `manager`, `admin`, `cisco`, `community`, `snmp`, `monitor`, `secret`, şirket veya cihaz adı.

> **Not:** Bazı sistemler sürüme duyarlıdır. v2c ile cevap gelmezse aynı community string'i v1 ile de dene.

---

## 2. Sözlük saldırısı (community string brute force)

SNMP UDP kullandığı ve yanlış community string'e hiç cevap vermediği için çok sayıda deneme hızlıca yapılabilir. Hesap kilitleme gibi bir mekanizma da yoktur.

**onesixtyone** (adını 161 portundan alır, en hızlı araçtır):

```bash
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt 10.10.10.10
onesixtyone -c community.txt -i hedefler.txt          # birden fazla hedef
```

Örnek çıktı:

```
10.10.10.10 [public] Hardware: Intel64 Family 6 ... Software: Windows Version 6.3 (Build 17763 Multiprocessor Free)
10.10.10.10 [private] Hardware: Intel64 Family 6 ...
```

**Nmap snmp-brute:**

```bash
sudo nmap -sU -p 161 --script snmp-brute 10.10.10.10
sudo nmap -sU -p 161 --script snmp-brute --script-args snmp-brute.communitiesdb=community.txt 10.10.10.10
```

**Hydra:**

```bash
hydra -P community.txt 10.10.10.10 snmp
```

**Metasploit:**

```bash
msf6 > use auxiliary/scanner/snmp/snmp_login
msf6 > set RHOSTS 10.10.10.10
msf6 > set PASS_FILE community.txt
msf6 > run
```

`snmp_login` modülü bulunan community string'in **read-only mi read-write mı** olduğunu da raporlar. RW bir community string, okumanın ötesinde değişiklik yapma imkânı verdiği için ayrı ve yüksek önemli bir bulgudur.

---

## 3. Trafikten dinlemek

v1 ve v2c'de community string her pakette düz metin olarak gider. Saldırgan manager ile agent arasındaki trafiği görebiliyorsa (ARP spoofing, SPAN portu, ele geçirilmiş bir makine) community string'i doğrudan okuyabilir.

**Wireshark filtresi:**

```
snmp
snmp.community
```

```bash
sudo tcpdump -i eth0 -n -A udp port 161 or udp port 162
```

Paket detayında `community: <değer>` alanı açıkça görünür. Agent'tan manager'a giden trap paketleri de aynı community string'i taşıdığı için, 162/UDP trafiği de dinlenmeye değer. Bu yöntem, en güçlü community string bile seçilse v1/v2c'nin neden güvensiz olduğunu gösterir: şifreleme olmadığı için parola ağda açıkça dolaşır.

---

## Özet

- SNMP yanlış community string'e hiç cevap vermez; önce **161/UDP**'yi UDP taramasıyla doğrula.
- İlk adım varsayılanları denemektir: `public` (RO), `private` (RW). v2c cevap vermezse v1 ile de dene.
- Sözlük saldırısı için **onesixtyone** (en hızlı), Nmap `snmp-brute`, Hydra ve Metasploit `snmp_login` kullanılır; lockout yoktur.
- `snmp_login` ve benzeri araçlar community string'in RO mu RW mı olduğunu raporlar; **RW ayrı ve yüksek önemli bir bulgudur**.
- v1/v2c'de community string **düz metin** gider; trafiği görebilen biri onu sniffing ile doğrudan okur.

---

Devamı:
- [SNMP Enumeration Nedir](00-Nedir.md)
- [SNMP ile Bilgi Toplama](02-SNMP-ile-Bilgi-Toplama.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)