# NFS Enumeration

NFS (Network File System), çoğunlukla Unix/Linux sistemlerinde kullanılan bir ağ dosya paylaşım protokolüdür; uzaktaki bir dizini yerel bir klasörmüş gibi bağlamayı (mount) sağlar. Yanlış yapılandırılmış NFS, kimlik doğrulaması zayıf veya hiç olmadan tüm bir dizini ağa açabilir.

NFS enumeration ile elde edilebilecekler:

- Sunucunun **export ettiği dizinler** (paylaşılan klasörler)
- Bu dizinlere **hangi hostların/ağların** erişebildiği
- Dizinlerdeki dosya ve izin yapısı
- `no_root_squash` gibi tehlikeli yapılandırmalar (uzaktan root erişimi)

---

## Portlar

| Port | Protokol | Servis |
|------|----------|--------|
| **111** | TCP/UDP | Portmapper / rpcbind (RPC servislerini eşler) |
| **2049** | TCP/UDP | NFS |

NFS, RPC üzerinde çalışır. Önce **portmapper (111)** sorgulanıp hangi RPC servislerinin hangi portta çalıştığı öğrenilir, sonra NFS'e (2049) gidilir.

---

## Komutlar

**RPC servislerini listele (portmapper):**

```bash
rpcinfo -p 10.10.10.10
```

Çıktıda `nfs`, `mountd`, `portmapper` gibi servisler ve portları görünür. `mountd` ve `nfs` satırları varsa hedefte NFS çalışıyordur.

**Export edilen dizinleri listele:**

```bash
showmount -e 10.10.10.10          # export listesi (en önemli komut)
showmount -a 10.10.10.10          # o an mount etmiş istemciler
showmount -d 10.10.10.10          # mount edilmiş dizinler
```

`showmount -e` örnek çıktısı:

```
Export list for 10.10.10.10:
/home/share   *
/backup       10.10.10.0/24
/etc          (everyone)
```

`*` veya `(everyone)` görünen satırlar, dizinin **herkese** açık olduğunu gösterir — ciddi bir yanlış yapılandırmadır.

**Dizini bağlamak (lab ortamında, izinli):**

```bash
sudo mkdir /mnt/nfs
sudo mount -t nfs 10.10.10.10:/home/share /mnt/nfs -o nolock
ls -la /mnt/nfs
```

> **Kritik nokta:** `/etc/exports` dosyasında bir dizin `no_root_squash` ile export edilmişse, uzaktan bağlanan istemci dizinde **root** olarak işlem yapabilir. Saldırgan buraya SUID bir ikili bırakıp ayrıcalık yükseltebilir. Varsayılan `root_squash` ayarı uzaktaki root'u `nobody` kullanıcısına indirger ve bunu engeller.

---

## Araçlar

| Araç | Özelliği |
|------|----------|
| **RPCScan** | RPC servislerini (NFS dahil) hızlıca tarar ve raporlar |
| **SuperEnum** | Çok sayıda servis için otomatik enumeration; NFS/RPC dahil |
| **nfsshell** | NFS paylaşımlarıyla etkileşimli çalışma (UID/GID taklidi dahil) |
| **showmount** | Export listeleme (yukarıda) |
| **Nmap NSE** | `nfs-showmount`, `nfs-ls`, `nfs-statfs` |

**Nmap:**

```bash
sudo nmap -p 111,2049 --script nfs-showmount 10.10.10.10    # export listesi
sudo nmap -p 111,2049 --script nfs-ls,nfs-statfs 10.10.10.10 # dizin içeriği ve istatistik
```

---

## Lab'da dene

RedOps'ta bir Linux VM'de NFS sunucusu kur (`/etc/exports` içine bir test dizini ekle), sonra Kali'den:

1. `rpcinfo -p <hedef>` ile NFS/mountd servislerini doğrula.
2. `showmount -e <hedef>` ile export listesini çek.
3. Dizini `mount -t nfs` ile bağla ve dosyalara eriş.
4. `/etc/exports`'ta aynı dizini bir kez `root_squash`, bir kez `no_root_squash` ile export edip farkı gözlemle — ikincisinde uzaktan root ile dosya oluşturabildiğini gör. Bu, en tehlikeli NFS yanlış yapılandırmasını somutlaştırır.

---

## Özet

- NFS, Unix/Linux dosya paylaşım protokolüdür; **111** (portmapper) + **2049** (NFS) portlarında çalışır.
- `rpcinfo -p` RPC servislerini, `showmount -e` **export edilen dizinleri** listeler. `*`/`everyone` = herkese açık.
- `no_root_squash` export'u uzaktan **root erişimi** verir ve ayrıcalık yükseltmeye açıktır; varsayılan `root_squash` bunu engeller.
- Araçlar: **RPCScan**, **SuperEnum**, **nfsshell**, Nmap `nfs-*` scriptleri.

---

Devamı:
- [NTP Enumeration](00-NTP-Enumeration.md)
- [Tespit ve Savunma](02-Tespit-ve-Savunma.md)
