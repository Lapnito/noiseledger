# NoiseLedger: Spectrum Analyzer - sınırlamalar

Geliştirici tarafından güncel tutulur (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde doğrulandı.

NoiseLedger, ses seviyesini dahili mikrofonla tahmin eden bir telefon uygulamasıdır. Sertifikalı bir ölçüm cihazı değildir.

## NoiseLedger ne kadar doğru ölçer?

NoiseLedger ölçümleri yaklaşıktır ve cihazdan cihaza değişir, çünkü uygulama telefonun dahili mikrofonunu kullanır. Google Play sayfası, ölçümleri iyileştirmek için kalibrasyon sihirbazının kullanılmasını önerir. Bu sayfadaki doğruluk notu şöyledir: "This is a useful indicator, not a certified instrument." (bu sertifikalı bir cihaz değil, yararlı bir göstergedir).

## NoiseLedger'ı yasal veya iş yeri mevzuatına uygunluk ölçümleri için kullanabilir miyim?

Hayır. Yasal ölçümler, iş yeri mevzuatına uygunluk ölçümleri veya güvenlik açısından kritik ölçümler için kalibre edilmiş Sınıf 1 veya Sınıf 2 bir ses seviyesi ölçer kullanın. Bu uyarı Google Play sayfasında yer alır ve gürültü dozimetresi için de geçerlidir. Geliştiricinin README dosyası, bir dışa aktarımın bazen gayriresmî kanıt olarak kabul edildiğini, ancak resmî yasal veya düzenleyici işlemler için kalibre edilmiş Sınıf 1 veya Sınıf 2 bir cihaz gerektiğini ekler.

## NoiseLedger ölçümleri ne zaman güvenilir değildir?

NoiseLedger, aralığın sessiz ve gürültülü uçlarında en az güvenilirdir. Geliştiricinin iPhone için yazdığı README dosyası şu sınırları verir:

- Yaklaşık 30 dB'nin altında mikrofonun kendi gürültüsü baskın hale gelir. Sessiz bir oda yaklaşık 35 dB gösterebilir.
- Yaklaşık 110 dB'nin üzerinde mikrofon kırpılır. Uygulamanın kırpılma algılaması bu olduğunda sizi uyarır.
- 40 ile 95 dB arasında README, kalibrasyondan sonra ölçümlerin 2 ila 3 dB içinde olduğunu belirtir.

Mağaza sayfaları hiçbir doğruluk değeri vermez. README'deki sayıları sertifikalı bir teknik özellik olarak değil, geliştiricinin yönlendirmesi olarak değerlendirin.

## NoiseLedger ses kaydı yapar mı?

Hayır. NoiseLedger sesi anlık olarak analiz eder ve asla kaydetmez, saklamaz veya yüklemez. Bir olayın sesini tekrar dinleyemezsiniz. Rapor, gürültünün ne olduğunu değil, seviyeleri ve zamanları gösterir.

## NoiseLedger cihazlar arasında senkronize olur mu?

Hayır. NoiseLedger'da hesap ve bulut olmadığı için ölçümler tek bir cihazda kalır. Verileri PDF, CSV veya PNG olarak dışa aktararak taşırsınız.

## Mağazalar hangi bilgileri belirtmiyor?

- En düşük Android sürümü: mağaza sayfasında belirtilmemiş
- İndirme boyutu: mağaza sayfasında belirtilmemiş

## Ne zaman başka bir araç daha iyi bir seçimdir?

Bir ölçümün yasal, düzenleyici veya güvenlikle ilgili bir ortamda geçerli olması gerekiyorsa kalibre edilmiş Sınıf 1 veya Sınıf 2 bir ses seviyesi ölçer seçin.
