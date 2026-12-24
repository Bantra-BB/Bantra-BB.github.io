# LLMNR / NBT-NS Poisoning

## LLMNR / NBT-NS Nedir ?
LLMNR (Link-Local Multicast Name Resolution) ve NBT-NS (NetBIOS Name Service), Windows işletim sistemlerinde aynı ağda bulunan hostlar'da DNS'in çözemediği durumda devreye girip yerel ağda name resoloution işlemini yapmak için kullanılan bileşenlerdir. Yani yedek name resoloution melanizmasıdır.

LLMNR --> UDP 5335
NBT-NS --> UDP 137

Çalışma mantığı DNS'in isim sorgusunu çözemediği durumlarda, host yerel ağda "aradığım ada sahip bir host var mı?" şeklinde unauthenticated bir UDP broadcast başlatılmaktadır. İlgili host da bu isteğe cevap vermesinin ardından bağlantı kurulur.

---

## Saldırının İleyişi
UDP broadcast isteği unauthenticated olarak yapıldığı için ağı pasif şekilde dinleyen saldırgan broadcast'i yakalar ve hedef host gibi davranarak bağlantıyı kabul eder. Ardından Metasploit gibi araçlarla isteği bir rouge sunucuya yönlendirip kimlik doğrulama sürecini başlatır. Kimlik doğrulama sırasında kurban NTLMv2 hash'ini bu rouge sunucuya gönderir ve bu sayede saldırgan hash bilgisini ele geçirmiş olur.

Genellikle NTLM Relay saldırısının ilk adımı olarak uygulanır. Hash alındıktan sonra saldırgan bu doğrulamayı offline kırar ya da başka bir hedefe relay eder.

---

## Savunma

- LLMNR ve NBT-NS servislerini kapatma.
- SMB signing (relay saldırısını önler)
- İlgili portların izlenmesi
- Event ID 4697 ve 7045 in izlenmesi
- DWORD registry değişikliklerinin izlenmesi
- Network segmentation ile poisoning etkisinin sınırlanması
- IDS/IPS işe şüpheli trafiğin engellenmesi, packet filtering ile LLMNR/NBT-NS trafiğinin bloklanması
- Kritik servisler için statik DNS kayıtlarının kullanılması
- NAC ile yetkisiz cihazların ağa katılmasının engellenmesi
