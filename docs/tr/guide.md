# NoiseLedger: Spectrum Analyzer - kullanım kılavuzu

Geliştirici tarafından güncel tutulur (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde doğrulandı.

Bu kılavuz, NoiseLedger ile ses seviyesini ölçmeyi, gece boyunca kayıt yapmayı ve rapor dışa aktarmayı gösterir.

## NoiseLedger'ı kullanmak için neye ihtiyacım var?

NoiseLedger yüklü bir iPhone veya Android telefona ihtiyacınız var. Uygulama telefonun dahili mikrofonunu kullandığı için mikrofon erişimi gerekir. Hesaba, aboneliğe veya internet bağlantısına ihtiyacınız yoktur.

## Bir odanın ne kadar gürültülü olduğunu nasıl ölçerim?

1. NoiseLedger'ı telefonunuzun mağazasından yükleyin. Bkz. [Nereden indirilir](availability.md).
2. Uygulamayı açın ve mikrofon erişimine izin verin.
3. Frekans ağırlıklandırmasını seçin: A, C veya Z. Geliştiricinin README dosyası gürültü şikâyetleri, iş yeri gürültüsü ve uykuyla ilgili sorular için A ağırlıklandırmayı önerir.
4. Tepkiyi seçin: ani sesler için FAST, havalandırma veya uzaktaki trafik gibi sabit sesler için SLOW.
5. Anlık dB değerini MIN, Leq ve MAX ile birlikte okuyun.
6. Kırpılma uyarısı görünürse mikrofon sınırına ulaşmıştır.

## Ölçümleri gerçek bir cihaza nasıl daha çok yaklaştırırım?

1. Kalibrasyon sihirbazını çalıştırın.
2. Ölçüm, referans ses seviyesi ölçerle eşleşene kadar ayarlayın.

iPhone'da App Store açıklaması, yaklaşık 30 iPhone modeli için yerleşik düzeltme profilleri olduğunu belirtir.

## Gece boyunca gürültüyü nasıl kaydederim?

1. Gece kaydını başlatın. Google Play sayfası sessiz gece ön ayarından söz eder.
2. Kaydın kendiliğinden bitmesini istiyorsanız otomatik durdurma zamanlayıcısını ayarlayın.
3. Sonra kaydı gürültü kaydı geçmişinde bulun.

## Raporu kanıt olarak nasıl dışa aktarırım?

1. Ölçümü gürültü kaydı geçmişinde açın.
2. Kaydın sonradan anlaşılır olması için etiket, not veya işaretçi ekleyin.
3. Grafik, istatistikler ve eşik aşımı tablosu içeren çok sayfalı PDF raporunu dışa aktarın.
4. Ya da standart paylaşım menüsüyle CSV veya PNG dışa aktarın.

## İş yerinde gürültüye maruz kalmayı nasıl kontrol ederim?

1. Gürültü dozimetresini açın.
2. Standardı seçin: NIOSH (85 dB, 3 dB değişim oranı) veya OSHA (90 dB, 5 dB).
3. Anlık doz %, TWA ve günlük sınıra kadar tahmini süreyi okuyun.

Bu, mevzuata uygunluk ölçümü değil, gayriresmî bir kontroldür. Bkz. [Sınırlamalar](limitations.md).

## Verilerimi nasıl silerim?

Google Play sayfasında belirtildiği gibi, tüm verileri istediğiniz zaman Ayarlar'dan silebilirsiniz.

## Uygulama olmadan gürültüyü nasıl ölçerim?

Kalibre edilmiş Sınıf 1 veya Sınıf 2 bir ses seviyesi ölçer kullanın. Google Play sayfası bunu yasal ölçümler, iş yeri mevzuatına uygunluk ölçümleri veya güvenlik açısından kritik ölçümler için önerir.
