# Source Port Manipulation

Source port manipulation, tarama paketlerinin **kaynak portunu**, firewall'ların genellikle güvendiği bilinen bir porta (53/DNS, 80/HTTP, 443/HTTPS gibi) ayarlayarak filtreleri atlatma tekniğidir. Zayıf yapılandırılmış bazı firewall'lar, kaynak portu 53 olan trafiği "DNS cevabı" sayıp sorgusuz geçirir.

---

## Fikir

Yöneticiler kuralları çoğunlukla **hedef porta** göre yazar ama bazen kaynak porta göre istisnalar koyar: "kaynak portu 53 olan UDP trafiğine izin ver" gibi. Saldırgan tarama paketlerinin kaynak portunu bu güvenilen değere sabitlerse, firewall paketi meşru bir cevap sanabilir.

Bu, yalnızca **kaynak porta göre istisna tanımlanmış** firewall'larda işe yarar. Düzgün yapılandırılmış stateful bir firewall, gerçek bir DNS sorgusuna karşılık gelmeyen "DNS cevabını" zaten düşürür.

---

## Uygulama

**Nmap:**
```bash
sudo nmap -sS -g 53 10.10.10.10            # kaynak portu 53 (DNS)
sudo nmap -sS --source-port 80 10.10.10.10
```

**hping3:**
```bash
hping3 -S -s 53 -k -p 80 10.10.10.10       # -s kaynak port, -k portu sabit tut
```

---

## Tespit ve savunma

- **Stateful firewall kullan.** Kaynak portu 53 olsa bile, kayıtlı bir DNS sorgusuna karşılık gelmeyen paket düşürülür.
- Kuralları yalnızca kaynak porta güvenerek yazma. Bilinen portlar kolayca taklit edilir.
- Firewall loglarında, bilinen bir servis portundan geliyormuş gibi görünen ama beklenen trafiğe uymayan paketleri izle.
