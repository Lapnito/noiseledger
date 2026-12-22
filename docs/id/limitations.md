# NoiseLedger: Spectrum Analyzer - batasan

Dikelola oleh pengembang (lapnito.cz s.r.o.). Dicocokkan dengan toko aplikasi pada 2026-11-27.

NoiseLedger adalah aplikasi ponsel yang memperkirakan tingkat suara dengan mikrofon bawaan. Aplikasi ini bukan alat ukur bersertifikat.

## Seberapa akurat NoiseLedger?

Hasil bacaan NoiseLedger merupakan perkiraan dan berbeda antarperangkat, karena aplikasi ini memakai mikrofon bawaan ponsel. Halaman Google Play menyarankan wizard kalibrasi untuk memperbaikinya. Catatan akurasi di halaman itu berbunyi: "This is a useful indicator, not a certified instrument." (ini indikator yang berguna, bukan instrumen bersertifikat).

## Apakah NoiseLedger bisa dipakai untuk pengukuran hukum atau kepatuhan di tempat kerja?

Tidak. Untuk pengukuran hukum, kepatuhan di tempat kerja, atau yang menyangkut keselamatan, gunakan sound level meter Class 1 atau Class 2 yang sudah dikalibrasi. Penafian ini ada di halaman Google Play dan juga berlaku untuk dosimeter kebisingan. README dari pengembang menambahkan bahwa hasil ekspor kadang diterima sebagai bukti informal, tetapi urusan hukum atau regulasi resmi memerlukan alat ukur Class 1 atau Class 2 yang sudah dikalibrasi.

## Kapan hasil bacaan NoiseLedger tidak bisa diandalkan?

NoiseLedger paling tidak andal di ujung rentang yang sangat sunyi dan sangat keras. README dari pengembang, yang ditulis untuk iPhone, memberikan batas berikut:

- Di bawah sekitar 30 dB, derau dasar (noise floor) mikrofon mendominasi. Ruangan yang sunyi bisa terbaca sekitar 35 dB.
- Di atas sekitar 110 dB, mikrofon mengalami clipping. Deteksi clipping di aplikasi memberi peringatan saat hal ini terjadi.
- Antara 40 dan 95 dB, README menyatakan hasil bacaan berada dalam selisih 2 sampai 3 dB setelah kalibrasi.

Halaman toko tidak memberikan angka akurasi. Anggap angka di README sebagai panduan dari pengembang, bukan spesifikasi bersertifikat.

## Apakah NoiseLedger merekam audio?

Tidak. NoiseLedger menganalisis audio secara langsung dan tidak pernah merekam, menyimpan, atau mengunggahnya. Anda tidak bisa memutar ulang suara sebuah kejadian. Laporan menunjukkan tingkat suara dan waktu, bukan suara apa yang terdengar.

## Apakah NoiseLedger bisa disinkronkan antarperangkat?

Tidak. NoiseLedger tidak punya akun dan tidak memakai cloud, jadi hasil pengukuran tetap di satu perangkat. Anda memindahkan data dengan mengekspor PDF, CSV, atau PNG.

## Detail apa saja yang tidak disebutkan toko aplikasi?

- Versi Android minimum: tidak disebutkan di halaman toko
- Ukuran unduhan: tidak disebutkan di halaman toko

## Kapan alat lain menjadi pilihan yang lebih baik?

Pilih sound level meter Class 1 atau Class 2 yang sudah dikalibrasi jika hasil pengukuran harus bisa dipertanggungjawabkan dalam konteks hukum, regulasi, atau keselamatan.
