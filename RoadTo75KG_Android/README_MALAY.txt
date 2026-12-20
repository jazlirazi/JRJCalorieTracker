ROADTO75KG — PROJEK ANDROID (ANDROID STUDIO)

Ini ialah projek sumber Android Studio yang membungkus aplikasi RoadTo75KG dalam Android WebView.
Ia bukan APK siap pasang. APK perlu dibina menggunakan Android Studio pada komputer.

CARA BINA APK:
1. Pasang Android Studio versi semasa.
2. Extract folder RoadTo75KG_Android.
3. Android Studio > Open > pilih folder RoadTo75KG_Android.
4. Tunggu Gradle Sync selesai. Pastikan Android SDK Platform 35 dipasang.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug biasanya berada di app/build/outputs/apk/debug/app-debug.apk.
7. Pindahkan APK ke telefon Android dan benarkan pemasangan daripada sumber tersebut jika diminta.

FUNGSI:
- Paparan dashboard RoadTo75KG.
- Rekod makanan mengikut tarikh dan jumlah kalori.
- Pilih/ambil gambar melalui pemilih imej Android.
- Rekod berat dan sasaran 75 kg.
- Data disimpan secara setempat dalam WebView (localStorage).
- Analisis gambar memerlukan internet dan OpenAI API key yang dimasukkan dalam Tetapan aplikasi.

PENTING:
- Anggaran kalori AI tidak semestinya tepat; semak kuantiti dan ubah kalori sebelum simpan.
- API key yang dimasukkan disimpan pada peranti dan digunakan terus oleh aplikasi. Jangan edarkan APK yang mengandungi API key peribadi; untuk aplikasi awam, perlukan backend yang selamat.
- Data setempat boleh hilang jika data aplikasi dipadam atau aplikasi dinyahpasang. Eksport CSV secara berkala.
- Projek ini belum diuji pada peranti Android fizikal dan APK belum dikompilasi dalam persekitaran ini.
