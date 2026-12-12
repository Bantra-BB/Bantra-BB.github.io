# NTP ve NFS Enumeration — Tespit ve Savunma

NTP ve NFS, her ikisi de iç ağda meşru işler yapan servislerdir ama varsayılan/gevşek yapılandırmaları çok bilgi sızdırır. Savunmanın özü: gereksiz sorgu türlerini kapatmak, erişimi yetkili host'larla sınırlamak ve en tehlikeli yapılandırma hatalarını (monlist açık, `no_root_squash`, herkese açık export) ortadan kaldırmaktır.

---

## NTP tarafı

**Tespit:**
- Tek kaynaktan **123/UDP**'ye gelen çok sayıda `mode 7` (monlist) veya `mode 6` (ntpq) sorgusu.
- Küçük istek → çok büyük cevap deseni (amplification imzası).
- Wireshark: `ntp.flags.mode == 7` (monlist/mode 7 sorguları), `ntp`.

**Savunma:**
- **monlist'i kapat:** `ntpd` 4.2.7 öncesi sürümlerde `restrict` satırlarına `noquery` ekle; mümkünse güncel sürüme geç (monlist zaten kaldırıldı).
- `ntp.conf` içinde varsayılan olarak her şeyi kısıtla, sadece gerekeni aç:
  ```
  restrict default nomodify notrap nopeer noquery
  restrict 127.0.0.1
  restrict 10.10.10.0 mask 255.255.255.0 nomodify notrap
  ```
- `noquery` sorguları, `nomodify` uzaktan ayar değişikliğini engeller.
- İç NTP sunucusunu yalnızca güvenilir üst katman (stratum) kaynaklarıyla senkronize et; dış ağa 123/UDP'yi gereksiz açma.
- Mümkünse **NTS (Network Time Security)** veya kimlik doğrulamalı NTP kullan.

---

## NFS tarafı

**Tespit:**
- Tek kaynaktan **111** ve **2049**'a gelen `rpcinfo` / `showmount` sorguları.
- Beklenmeyen host'lardan gelen `MNT` (mount) çağrıları.
- Sunucu loglarında (`/var/log/syslog`, `rpc.mountd` kayıtları) yetkisiz mount denemeleri.

**Savunma:**
- **Export'ları host/ağ ile sınırla:** `/etc/exports`'ta asla `*` veya herkese açık bırakma; yalnızca belirli IP/subnet'e izin ver:
  ```
  /srv/share   10.10.10.0/24(ro,root_squash,no_subtree_check)
  ```
- **`root_squash`'ı koru**, `no_root_squash` kullanma. Uzaktaki root'un `nobody`'ye indirgenmesi kritik bir koruma katmanıdır.
- Gerekmedikçe dizinleri **salt okunur (`ro`)** export et.
- **NFSv4** kullan ve mümkünse **Kerberos (sec=krb5/krb5p)** ile kimlik doğrula; NFSv3'ün IP tabanlı zayıf güvenine güvenme.
- **111 ve 2049**'u perimeter firewall'da dış ağa tamamen kapat; NFS internete asla açık olmamalı.
- Portmapper/rpcbind erişimini `/etc/hosts.allow` – `/etc/hosts.deny` veya firewall ile yetkili host'lara daralt.

---

## Özet

| | NTP | NFS |
|---|-----|-----|
| Port | 123/UDP | 111 + 2049 |
| En tehlikeli hata | `monlist` açık (bilgi + DDoS) | `no_root_squash`, `*` export |
| Ana önlem | `restrict ... noquery`, güncel sürüm | host-bazlı export, `root_squash`, `ro` |
| Ağ | 123'ü dışarı kapat | 111/2049'u dışarı kapat |
| Güçlü seçenek | NTS / kimlik doğrulamalı NTP | NFSv4 + Kerberos (krb5p) |

- NTP'de `monlist`'i kapat, `restrict` ile sorguları kısıtla.
- NFS'te export'ları host/subnet ile sınırla, `root_squash`'ı koru, salt okunur ve NFSv4+Kerberos tercih et.
- Her iki servisin de portlarını dış ağa kapat.

---

Devamı:
- [NTP Enumeration](00-NTP-Enumeration.md)
- [NFS Enumeration](01-NFS-Enumeration.md)
