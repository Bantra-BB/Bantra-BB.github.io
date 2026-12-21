# System Hacking — Genel Bakış ve Hedefler

> **Durum:** ✅ İşlendi  ·  **Kaynak:** CEH v13 Module 06 (s. 1–4)
> **Kapsam:** Modülün amacı, dört faz, kapsanan ek konular, Gaining Access'e giriş

---

## System Hacking'in yeri

System hacking, bir saldırının genellikle nihai hedefidir — saldırganın asıl "içeri girdiği" aşama. Ama tek başına durmaz: footprinting, scanning, enumeration ve vulnerability analysis aşamalarında toplanan bilgiler burada kullanılır. Yani önceki fazların çıktısı (açık portlar, kullanıcı adları, servis sürümleri, tespit edilen zafiyetler) system hacking'in girdisidir. Bu zincir mantığını kafanda tutmak önemli, çünkü CEH soruları sık sık "şu bilgi hangi aşamada toplandı, nerede kullanılır" diye ilişkilendirir.

## Saldırının dört fazı (modülün iskeleti)

Modül, system hacking'i dört faza böler. Bu dört faz hem öğrenme hedefleri hem de saldırının gerçek akışıdır:

1. **Gaining Access (Erişim sağlama):** Password cracking ve vulnerability exploitation ile sisteme ilk ayak basma. Genelde düşük yetkili bir erişimle başlar.
2. **Privilege Escalation (Yetki yükseltme):** Düşük yetkili erişimi administrator/SYSTEM/root yetkisine çıkarma.
3. **Maintaining Access (Erişimi sürdürme):** Zararlı programları gizleyip kalıcılık (persistence) ve uzaktan erişim sağlama — backdoor, trojan, rootkit.
4. **Clearing Logs / Covering Tracks (İz temizleme):** Saldırı kanıtlarını silerek tespit edilmekten kaçınma.

Bu sıra tesadüf değil: her faz bir öncekinin sonucuna dayanır. Erişim olmadan yetki yükseltemezsin, yetki olmadan kalıcılık kuramaz ve logları temizleyemezsin.

## Modülün kapsadığı ek konular

Dört fazın yanında modül şu başlıkları da işler ve CEH bunları ayrıca sorar: farklı **rootkit türleri**, **steganography ve steganalysis**, ve her faz için **countermeasures** (karşı önlemler). Steganography'nin burada olması kafa karıştırabilir ama CEH onu "maintaining access / veri gizleme" bağlamında bu modüle koyar.

## Gaining Access — ilk fazın üç yolu

Gaining Access fazında saldırganın sisteme girmek için kullandığı üç ana teknik ailesi vardır:

- **Cracking passwords (parola kırma):** En yaygın yol. Hedefin parolasını ele geçirmek veya kırmak. Modülün en uzun bölümü budur.
- **Exploiting buffer overflows:** Bir programın bellek yönetimindeki hatayı kullanarak kod çalıştırma.
- **Exploiting identified vulnerabilities:** Keşif aşamasında tespit edilen bilinen zafiyetleri (örn. yamasız bir servis) sömürme.

Modül, "Cracking Passwords" başlığıyla başlar ve bunun ilk alt konusu **Microsoft Authentication**'dır — çünkü bir parolayı kırmadan önce parolanın sistemde nasıl saklandığını ve doğrulandığını anlamak gerekir.
