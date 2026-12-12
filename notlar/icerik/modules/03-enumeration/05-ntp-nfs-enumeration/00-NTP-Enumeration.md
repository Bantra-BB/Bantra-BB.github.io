# NTP Enumeration

NTP (Network Time Protocol), ağdaki cihazların saatlerini merkezi bir zaman kaynağıyla senkronize etmesini sağlar. Kerberos gibi protokoller doğru saate bağımlı olduğu için NTP kurumsal ağlarda neredeyse her yerde çalışır. Sorun şu ki, NTP sunucuları sorgulandığında kendileriyle senkronize olan **istemcilerin listesini** ve kendi sistem bilgilerini sızdırabilir.

NTP enumeration ile elde edilebilecekler:

- NTP sunucusuyla konuşan **hostların listesi** (IP adresleri)
- Bu hostların **işletim sistemi** ve bazen **hostname** bilgisi
- NTP sunucusunun sürümü ve iç ağdaki konumu
- İç ağ yapısı hakkında ipuçları (hangi IP'ler aktif)

İç ağdaki IP listesi, saldırgan için doğrudan bir hedef envanteridir.

---

## Port

| Port | Protokol | Servis |
|------|----------|--------|
| **123** | UDP | NTP |

---

## Komutlar

NTP sorgulama araçları `ntp` paketiyle gelir. En önemli dördü:

| Komut | Ne yapar |
|-------|----------|
| `ntpdate` | Bir NTP sunucusundan saati sorgular/ayarlar |
| `ntpq` | NTP sorgu aracı; peer listesi ve değişkenleri okur |
| `ntpdc` | NTP'nin yönetim/tanılama sorguları (eski sürümlerde `monlist`) |
| `ntptrace` | Bir NTP sunucusunun zaman kaynağını hiyerarşide yukarı doğru izler |

**ntpq ile peer ve değişken okuma:**

```bash
ntpq -c readlist 10.10.10.10       # sunucu sistem değişkenleri
ntpq -c peers 10.10.10.10          # sunucunun senkronize olduğu peer'lar
ntpq -c associations 10.10.10.10   # association listesi
ntpq -p 10.10.10.10                # peer tablosu (kısa)
```

**ntpdc ile (eski/klasik):**

```bash
ntpdc -c monlist 10.10.10.10       # sunucuyla konuşan son 600 host
ntpdc -c sysinfo 10.10.10.10       # sistem bilgisi
ntpdc -c listpeers 10.10.10.10     # peer listesi
```

> **Kritik nokta:** `monlist` komutu, sunucuyla en son iletişim kuran 600 host'a kadar listeler — iç ağ keşfi için altın değerindedir. Aynı komut aynı zamanda **NTP amplification DDoS** saldırısının temelidir (küçük istek, çok büyük cevap). Bu nedenle modern NTP sürümlerinde (`ntpd` 4.2.7+) `monlist` varsayılan olarak kapatılmıştır. Açık bulunursa hem ciddi bir bilgi sızıntısı hem de bir DoS riskidir.

**ntptrace:**

```bash
ntptrace 10.10.10.10               # zaman kaynağını stratum hiyerarşisinde izle
```

---

## Nmap NSE

```bash
sudo nmap -sU -p 123 --script ntp-info 10.10.10.10        # sürüm ve sistem bilgisi
sudo nmap -sU -p 123 --script ntp-monlist 10.10.10.10     # monlist (açıksa host listesi)
```

`ntp-monlist` scripti, `monlist` açık bir sunucuda bağlı hostların listesini doğrudan döker.

---

## Diğer araçlar

| Araç | Özelliği |
|------|----------|
| **PRTG Network Monitor** | NTP dahil sensörlerle izleme |
| **Nmap** | `ntp-info`, `ntp-monlist` |
| **Wireshark** | NTP trafiğini ve mode 7 (monlist) paketlerini inceleme |
| **NTP Server Scanner** | NTP sunucularını tespit eden yardımcı araç |

---

## Özet

- NTP **123/UDP**'de çalışır; sorgulandığında **bağlı host listesini**, OS ve sürüm bilgisini sızdırabilir.
- Temel araçlar: `ntpq` (peers/readlist), `ntpdc` (monlist/sysinfo), `ntptrace`, `ntpdate`.
- **`monlist`** son 600 host'u listeler; hem keşif altını hem de DDoS amplification kaynağıdır — modern sürümlerde varsayılan kapalı.
- Nmap `ntp-info` ve `ntp-monlist` scriptleri aynı bilgiyi çeker.

---

Devamı:
- [NFS Enumeration](01-NFS-Enumeration.md)
- [Tespit ve Savunma](02-Tespit-ve-Savunma.md)
