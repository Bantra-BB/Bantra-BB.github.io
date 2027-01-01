# Offline Saldırılar

Offline saldırıda saldırgan, parolaların **geçerliliğini kendi sisteminde, başka bir konumda** dener — yani ele geçirdiği hash dosyasını hedefle teması keserek kırar. Saldırgan parolanın **nasıl saklandığını** gözlemler: kullanıcı adları ve parolalar okunabilir bir dosyada tutuluyorsa erişim kolaydır. Bu yüzden parola listesinin **okunamaz (tercihen şifreli)** tutulması önemlidir. Offline saldırı zaman alır ama hedefte hız sınırı/kilitlenme olmadığından başarı oranı yüksektir.

---

## Rainbow Table Attack (Önceden Hesaplanmış Hash'ler)

**Time-memory trade-off (zaman-bellek takası)** tekniğine dayanır. Mantık: tüm olası parolaların (sözlük + brute-force listeleri) hash'leri **önceden hesaplanıp** bir arama tablosuna (**rainbow table**) konur. Kırma anında saldırgan, yakaladığı hash'i bu tabloyla **karşılaştırır**; eşleşme bulursa parola çözülür. Böylece hesaplama yükü saldırı öncesine kaydırılır, kırma anında yalnızca hızlı bir tablo araması yapılır.

- **Computed Hashes:** Saldırgan olası parolaların hash'ini hesaplayıp önceden hazırlanmış tabloyla karşılaştırır.
- **Compare Hashes:** Yakalanan parola hash'i önceden hesaplanmış tabloyla karşılaştırılır; eşleşme = kırılmış parola.
- Tablo üretimi için `rtgen`, kırma için **RainbowCrack** kullanılır (RainbowCrack Windows 10'a kadar destekler).

> **Kritik:** Rainbow table yalnızca **tuzsuz (unsalted)** hash'lerde işe yarar. **Password salting** (hash öncesi rastgele dize ekleme) aynı parolaya farklı hash ürettirerek bu saldırıyı etkisiz kılar.

---

## Distributed Network Attack (DNA)

DNA, ağa yayılmış makinelerin **kullanılmayan işlem gücünü** birleştirerek parola korumalı dosyaları çözen bir tekniktir. Saldırgan merkezi bir konuma bir **DNA manager** kurar; ağdaki **DNA client**'lar buna erişir. DNA manager saldırıyı koordine eder ve anahtar arama uzayının küçük parçalarını ağdaki makinelere dağıtır. DNA client arka planda çalışır ve **yalnızca atıl (boşta) işlemci zamanını** kullanır; tüm client'ların gücü birleştirilerek parola kırılır. Bu saldırı için **Exterro Password Recovery Toolkit (PRTK)** gibi DNA araçlı araçlar kullanılır.

DNA'nın özellikleri: istatistik/grafik okuma, kullanıcı sözlükleri ekleme, belirli diller için optimizasyon, sözlük değiştirme, **stealth (gizli) client kurulumu** ve DNA server güncellenirken client'ların otomatik güncellenmesi.

---

## Özet

| Saldırı | Mantık | Not |
|---------|--------|-----|
| **Rainbow Table** | Time-memory trade-off; önceden hesaplanmış hash tablosu | Yalnızca tuzsuz hash'lerde; salting bozar |
| **Distributed Network Attack** | İşi ağdaki makinelere dağıtıp atıl CPU ile kırma | Merkezî DNA manager + DNA client'lar; PRTK |
