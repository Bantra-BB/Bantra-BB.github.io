# SNMP Enumeration Nedir

SNMP (Simple Network Management Protocol), ağdaki router, switch, firewall, sunucu, yazıcı gibi cihazları **uzaktan izlemek ve yönetmek** için kullanılan bir uygulama katmanı protokolüdür. Bant genişliği, CPU kullanımı, arayüz durumu gibi değerler SNMP ile toplanır; bazı ortamlarda cihaz yapılandırması da SNMP üzerinden değiştirilir.

SNMP enumeration, bu protokolü kullanarak cihazdan bilgi çekmektir. Community string bilinir veya tahmin edilirse saldırgan şunlara ulaşabilir:

- Hostlar, router'lar, cihazlar ve paylaşımlar gibi **ağ kaynakları**
- **ARP tabloları** ve **routing tabloları**
- Arayüzler, IP adresleri ve trafik istatistikleri
- Windows sistemlerde **kullanıcı hesapları**, çalışan süreçler, kurulu yazılımlar, açık portlar
- Cihaz modeli, OS sürümü, sistem açıklaması ve konum/iletişim bilgisi

---

## Mimari: manager ve agent

SNMP iki bileşenden oluşur:

- **Manager (NMS, Network Management Station):** Bilgiyi isteyen ve toplayan merkezi yönetim yazılımı. Örn. PRTG, Zabbix, SolarWinds.
- **Agent:** Yönetilen her cihazda çalışan yazılım. Cihazın bilgilerini tutar, manager'ın sorgularına cevap verir ve önemli olaylarda kendiliğinden uyarı (trap) gönderir.

```
  Manager (NMS)                                   Agent (cihaz)
       |  ---- GetRequest  (UDP 161) --------->     |
       |  <--- Response ------------------------    |
       |                                            |
       |  <--- Trap / Inform  (UDP 162) ---------   |   (olay olduğunda agent başlatır)
```

| Port | Kim dinler | Ne için |
|------|------------|---------|
| **161/UDP** | Agent | Manager'dan gelen sorgular (Get/Set) |
| **162/UDP** | Manager | Agent'tan gelen trap'ler |

Saldırgan kendini manager yerine koyar ve agent'ın **161/UDP** portuna sorgu gönderir.

---

## MIB ve OID

Agent'ın tuttuğu bilgiler **MIB (Management Information Base)** adı verilen hiyerarşik bir veritabanında düzenlenir. MIB'deki her nesnenin benzersiz bir adresi vardır: **OID (Object Identifier)**. OID'ler, noktalarla ayrılmış sayılardan oluşan bir ağaç yoludur:

```
1.3.6.1.2.1.1.5.0
│ │ │ │ │ │ │ │ └─ instance
│ │ │ │ │ │ │ └─── sysName
│ │ │ │ │ │ └───── system
│ │ │ │ │ └─────── mib-2
│ │ │ │ └───────── mgmt
│ │ │ └─────────── internet
│ │ └───────────── dod
│ └─────────────── org
└───────────────── iso
```

`1.3.6.1.2.1` (mib-2) standart nesneleri, `1.3.6.1.4.1` (enterprises) ise üreticilere özel nesneleri içerir. Örneğin `1.3.6.1.4.1.77` Microsoft'un LAN Manager ağacıdır ve Windows kullanıcı listesi bunun altındadır.

MIB'deki yönetilen nesneler iki türdür:

- **Scalar:** Tek bir değeri olan nesne (örn. cihazın adı, uptime).
- **Tabular:** Birden fazla satırdan oluşan, birbiriyle ilişkili değerler tablosu (örn. arayüz listesi, routing tablosu).

**Windows'taki Microsoft MIB dosyaları** (CEH'te sorulabilir):

| MIB dosyası | İçeriği |
|-------------|---------|
| `DHCP.MIB` | DHCP sunucusu ile istemciler arasındaki trafik |
| `HOSTMIB.MIB` | Host kaynakları: süreçler, yazılımlar, depolama |
| `LNMIB2.MIB` | Workstation ve Server servisleri: kullanıcılar, paylaşımlar, oturumlar |
| `MIB_II.MIB` | TCP/IP tabanlı ağ yönetimi (arayüzler, IP, TCP, UDP tabloları) |
| `WINS.MIB` | WINS servisi |

---

## SNMP sürümleri

| Sürüm | Kimlik doğrulama | Şifreleme | Not |
|-------|------------------|-----------|-----|
| **SNMPv1** | Community string (düz metin) | Yok | En eski sürüm |
| **SNMPv2c** | Community string (düz metin) | Yok | `GetBulkRequest` eklendi, hâlâ en yaygın sürüm |
| **SNMPv3** | Kullanıcı tabanlı (USM): kullanıcı adı + parola | Var (DES/AES) | Güvenli sürüm |

SNMPv3'te üç güvenlik seviyesi vardır:

- **noAuthNoPriv:** Kimlik doğrulama yok, şifreleme yok.
- **authNoPriv:** Kimlik doğrulama var (MD5/SHA), şifreleme yok.
- **authPriv:** Kimlik doğrulama ve şifreleme var. Önerilen seviye budur.

> **Kritik nokta:** v1 ve v2c'de community string ağda **düz metin** gider. Trafiği dinleyebilen biri (sniffing) community string'i doğrudan okuyabilir.

---

## Community string

v1 ve v2c'de kimlik doğrulamanın tek yolu **community string**'dir; aslında bir paroladan farksızdır. İki tür vardır:

| Tür | Varsayılan değer | Yetki |
|-----|------------------|-------|
| **Read-only (RO)** | `public` | Agent'taki bilgileri okuma |
| **Read-write (RW)** | `private` | Bilgileri okuma **ve değiştirme** |

Birçok cihaz bu varsayılan değerlerle gelir ve yöneticiler değiştirmeyi unutur. SNMP enumeration'ın ilk adımı bu yüzden **community string'i bulmaktır**.

RW community string ele geçirilirse risk okumanın ötesine geçer: saldırgan cihaz yapılandırmasını değiştirebilir, arayüzleri kapatabilir veya bazı cihazlarda yapılandırma dosyasını TFTP ile dışarı aktarabilir.

---

## SNMP mesaj türleri (PDU)

| PDU | Yön | Görevi |
|-----|-----|--------|
| `GetRequest` | Manager → Agent | Belirli bir OID'nin değerini ister |
| `GetNextRequest` | Manager → Agent | Bir sonraki OID'nin değerini ister (ağacı gezmek için) |
| `GetBulkRequest` | Manager → Agent | Çok sayıda OID'yi tek seferde ister (v2c ve sonrası) |
| `SetRequest` | Manager → Agent | Bir OID'nin değerini değiştirir (RW gerekir) |
| `Response` | Agent → Manager | Sorgulara cevap |
| `Trap` | Agent → Manager | Olay bildirimi, onay beklenmez |
| `InformRequest` | Agent → Manager | Onaylı olay bildirimi (v2c ve sonrası) |

`snmpwalk` gibi araçlar ağacı `GetNextRequest` (veya `GetBulkRequest`) ile baştan sona gezerek tüm MIB'i döker.

---

## Saldırı akışı

1. Scanning ile **161/UDP** açık cihazları bul (`nmap -sU -p 161`).
2. Community string'i bul: varsayılan değerleri dene, sözlük saldırısı yap veya trafikten dinle.
3. Bulunan community string ile MIB ağacını gez (`snmpwalk`, `snmp-check`).
4. Kritik OID'lerden kullanıcıları, süreçleri, yazılımları, açık portları, routing ve ARP tablolarını çek.
5. RW yetkisi varsa bunu ayrı bir bulgu olarak raporla.

---

## Özet

- SNMP, cihazları uzaktan izleme ve yönetme protokolüdür: **agent 161/UDP**'de sorgu dinler, **manager 162/UDP**'de trap alır.
- Bilgiler **MIB** içinde, **OID** adresleriyle tutulur. Nesneler scalar veya tabular olabilir.
- v1/v2c'de kimlik doğrulama yalnızca **düz metin community string**'dir. Varsayılanlar: `public` (RO), `private` (RW).
- **SNMPv3**, kullanıcı tabanlı kimlik doğrulama ve şifreleme sunan güvenli sürümdür (authPriv).
- Enumeration'ın ilk adımı community string'i bulmak, ikinci adımı MIB ağacını dökmektir.

---

Devamı:
- [Community String Keşfi](01-Community-String-Kesfi.md)
- [SNMP ile Bilgi Toplama](02-SNMP-ile-Bilgi-Toplama.md)
- [Tespit ve Savunma](03-Tespit-ve-Savunma.md)
