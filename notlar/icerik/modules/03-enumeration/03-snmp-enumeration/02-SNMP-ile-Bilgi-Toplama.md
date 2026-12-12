# SNMP ile Bilgi Toplama

Doğru community string bulunduktan sonra ikinci adım, agent'ın MIB ağacını dökerek içindeki bilgileri çıkarmaktır. Bu notta MIB ağacını gezen araçlar, CEH'te adı geçen GUI tarayıcılar ve en çok işe yarayan OID'ler var.

---

## snmpwalk: MIB ağacını dökme

`snmpwalk` (Net-SNMP paketi), bir OID'den başlayıp `GetNextRequest`/`GetBulkRequest` ile ağacın tamamını sırayla gezer ve her nesnenin değerini yazar. SNMP enumeration'ın temel aracıdır.

```bash
snmpwalk -v2c -c public 10.10.10.10                    # tüm MIB ağacı
snmpwalk -v2c -c public 10.10.10.10 system             # sadece system dalı
snmpwalk -v2c -c public 10.10.10.10 1.3.6.1.4.1.77     # Microsoft LAN Manager dalı
snmpwalk -v1  -c public 10.10.10.10                    # v1 ile dene
```

Belirli bir nesneyi tek tek sorgulamak için `snmpget`, ağacın belirli bir noktasını tablo halinde almak için `snmptable` kullanılır:

```bash
snmpget -v2c -c public 10.10.10.10 1.3.6.1.2.1.1.5.0   # sadece sysName
snmptable -v2c -c public 10.10.10.10 1.3.6.1.2.1.2.2   # arayüz tablosu
```

> **İpucu:** `-Oa` çıktıdaki değerleri okunur biçimde, `-On` ise isimleri sayısal OID olarak verir. MIB dosyaları kurulu değilse (`apt install snmp-mibs-downloader`) çıktı sayısal OID'ler halinde gelir.

---

## snmp-check: düzenli özet

`snmp-check`, snmpwalk'ın ham çıktısını kategorilere ayırıp okunur bir rapor sunar: sistem bilgisi, kullanıcılar, süreçler, çalışan servisler, kurulu yazılımlar, ağ arayüzleri, routing tablosu ve açık portlar.

```bash
snmp-check 10.10.10.10 -c public
snmp-check 10.10.10.10 -c public -v 2c
```

CEH lab'ında Windows hedefte en sık kullanılan araç budur; çıktı doğrudan "kullanıcılar", "paylaşımlar", "yüklü yazılımlar" başlıkları halinde gelir.

---

## İşe yarayan OID'ler

Elle sorgu yaparken en çok iş gören OID'ler (özellikle Windows hedeflerde):

| OID | İçeriği |
|-----|---------|
| `1.3.6.1.2.1.1.1.0` | Sistem açıklaması (OS, sürüm, donanım) |
| `1.3.6.1.2.1.1.5.0` | Sistem adı (hostname) |
| `1.3.6.1.2.1.25.1.6.0` | Çalışan süreç sayısı |
| `1.3.6.1.2.1.25.4.2.1.2` | Çalışan süreçlerin adları |
| `1.3.6.1.2.1.25.6.3.1.2` | Kurulu yazılımlar |
| `1.3.6.1.2.1.25.2.3.1` | Depolama birimleri |
| `1.3.6.1.4.1.77.1.2.25` | **Kullanıcı hesapları** (Windows LAN Manager) |
| `1.3.6.1.4.1.77.1.2.27` | Paylaşımlar |
| `1.3.6.1.2.1.2.2.1` | Ağ arayüzleri |
| `1.3.6.1.2.1.4.20` | IP adres tablosu |
| `1.3.6.1.2.1.4.21` | Routing tablosu |
| `1.3.6.1.2.1.4.22` | ARP tablosu (IP ↔ MAC) |
| `1.3.6.1.2.1.6.13.1` | Açık TCP bağlantıları ve portlar |

Örneğin Windows kullanıcı listesini çekmek:

```bash
snmpwalk -v2c -c public 10.10.10.10 1.3.6.1.4.1.77.1.2.25
```

---

## Nmap NSE ile SNMP

Nmap, community string bilindiğinde kategorik bilgi çeken hazır scriptler sunar:

```bash
sudo nmap -sU -p 161 --script snmp-info 10.10.10.10            # genel bilgi
sudo nmap -sU -p 161 --script snmp-sysdescr 10.10.10.10        # sistem açıklaması
sudo nmap -sU -p 161 --script snmp-processes 10.10.10.10       # çalışan süreçler
sudo nmap -sU -p 161 --script snmp-win32-users 10.10.10.10     # Windows kullanıcıları
sudo nmap -sU -p 161 --script snmp-win32-software 10.10.10.10  # kurulu yazılımlar
sudo nmap -sU -p 161 --script snmp-netstat 10.10.10.10         # ağ bağlantıları
sudo nmap -sU -p 161 --script snmp-interfaces 10.10.10.10      # arayüzler
```

Hepsini birden çalıştırmak için: `--script "snmp-*"`.

---

## CEH'te adı geçen diğer araçlar

| Araç | Öne çıkan özelliği |
|------|-------------------|
| **SnmpWalk** | Net-SNMP'nin komut satırı aracı (yukarıdaki) |
| **SoftPerfect Network Scanner** | GUI; IP aralığını tarar, SNMP bilgisini ve paylaşımları gösterir |
| **Network Performance Monitor (SolarWinds)** | Kurumsal SNMP izleme platformu |
| **OpUtils** | SNMP tabanlı IP adres ve switch port yönetimi araç seti |
| **PRTG Network Monitor** | SNMP ile cihaz ve trafik izleme |
| **Nsauditor** | SNMP dahil çok protokollü ağ denetim aracı |

---

## Lab'da dene

RedOps ortamında bir Windows Server VM'ine **SNMP Service** özelliğini ekleyip bir RO community string (`public`) tanımla, sonra Kali'den sırayla:

1. `sudo nmap -sU -p 161 <hedef>` ile portu doğrula.
2. `snmpwalk -v2c -c public <hedef> system` ile community string'i test et.
3. `snmp-check <hedef> -c public` ile toplu raporu al.
4. `snmpwalk ... 1.3.6.1.4.1.77.1.2.25` ile kullanıcı listesini çek ve `net user` çıktısıyla karşılaştır.

Bu lab, "yanlış yapılandırılmış tek bir SNMP servisinin" bir Windows sunucusu hakkında ne kadar bilgi sızdırdığını somut olarak gösterir.

---

## Özet

- **snmpwalk** MIB ağacını baştan sona döker; **snmpget** tek OID sorgular, **snmptable** tabloyu düzenli verir.
- **snmp-check** çıktıyı kullanıcılar/süreçler/yazılımlar/ağ başlıkları halinde özetler; Windows hedefte en pratik araçtır.
- Windows kullanıcı listesi `1.3.6.1.4.1.77.1.2.25` OID'inde; routing `...4.21`, ARP `...4.22` altında.
- Nmap `snmp-*` scriptleri aynı bilgileri kategorik olarak çeker.

---

Devamı:
- [SNMP Enumeration Nedir](00-Nedir.md)
- [Community String Keşfi](01-Community-String-Kesfi.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
