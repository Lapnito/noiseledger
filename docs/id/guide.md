# NoiseLedger: Spectrum Analyzer - panduan

Dikelola oleh pengembang (lapnito.cz s.r.o.). Dicocokkan dengan toko aplikasi pada 2026-11-27.

Panduan ini menjelaskan cara mengukur tingkat suara, merekam semalaman, dan mengekspor laporan dengan NoiseLedger.

## Apa yang saya perlukan untuk memakai NoiseLedger?

Anda memerlukan iPhone atau ponsel Android yang sudah terpasang NoiseLedger. Aplikasi ini memakai mikrofon bawaan ponsel, jadi perlu akses mikrofon. Anda tidak memerlukan akun, langganan, atau koneksi internet.

## Bagaimana cara mengukur seberapa bising sebuah ruangan?

1. Pasang NoiseLedger dari toko aplikasi untuk ponsel Anda. Lihat [Ketersediaan](availability.md).
2. Buka aplikasi dan izinkan akses mikrofon.
3. Pilih pembobotan frekuensi: A, C, atau Z. README dari pengembang menyarankan pembobotan A untuk keluhan kebisingan, kebisingan di tempat kerja, dan masalah tidur.
4. Pilih respons: FAST untuk suara yang tiba-tiba, SLOW untuk suara yang stabil seperti ventilasi atau lalu lintas di kejauhan.
5. Baca nilai dB langsung bersama MIN, Leq, dan MAX.
6. Jika muncul peringatan clipping, berarti mikrofon sudah mencapai batasnya.

## Bagaimana agar hasil bacaan lebih mendekati alat ukur sungguhan?

1. Jalankan wizard kalibrasi.
2. Sesuaikan sampai hasil bacaan sama dengan sound level meter acuan.

Untuk iPhone, deskripsi App Store menyebutkan profil offset bawaan untuk sekitar 30 model iPhone.

## Bagaimana cara merekam kebisingan semalaman?

1. Mulai perekaman semalaman. Halaman Google Play menyebutkan preset malam yang tenang.
2. Atur timer berhenti otomatis jika Anda ingin perekaman berhenti sendiri.
3. Setelah itu, cari rekamannya di riwayat log kebisingan.

## Bagaimana cara mengekspor laporan sebagai bukti?

1. Buka pengukuran di riwayat log kebisingan.
2. Tambahkan tag, catatan, atau penanda agar catatannya jelas di kemudian hari.
3. Ekspor laporan PDF multi-halaman yang berisi grafik, statistik, dan tabel pelampauan ambang batas.
4. Atau ekspor CSV atau PNG lewat lembar berbagi standar.

## Bagaimana cara memeriksa paparan kebisingan di tempat kerja?

1. Buka dosimeter kebisingan.
2. Pilih standar: NIOSH (85 dB, exchange rate 3 dB) atau OSHA (90 dB, 5 dB).
3. Baca dosis langsung dalam %, TWA, dan perkiraan waktu hingga batas harian.

Ini adalah pemeriksaan informal, bukan pengukuran kepatuhan. Lihat [Batasan](limitations.md).

## Bagaimana cara menghapus data saya?

Anda bisa menghapus semua data kapan saja dari Settings (Pengaturan), seperti yang dinyatakan halaman Google Play.

## Bagaimana cara mengukur kebisingan tanpa aplikasi?

Gunakan sound level meter Class 1 atau Class 2 yang sudah dikalibrasi. Halaman Google Play menyarankan ini untuk pengukuran hukum, kepatuhan di tempat kerja, atau yang menyangkut keselamatan.
