KANJI JLPT — VERSI BARU
======================

ISI PAKET
- index.html: aplikasi baru dengan pencarian kosakata, filter N5-N3, kanji, tata bahasa, kuis, flashcard, favorit, progres, ekspor/impor, tema gelap, audio TTS.
- manifest.webmanifest dan service-worker.js: dukungan PWA dan cache offline.
- icons/: ikon aplikasi.

DATA
Aplikasi memuat data OpenJLPT secara online dari:
https://github.com/evanclan/OpenJLPT
Dataset mencakup kosakata, kanji, dan tata bahasa N5, N4, N3. Data dicache setelah pertama kali berhasil dimuat.
Makna sumber OpenJLPT sebagian besar bahasa Inggris; aplikasi memetakan padanan bahasa Indonesia untuk sejumlah kosakata umum. Istilah lain tetap menampilkan glos sumber. Terjemahan Indonesia menyeluruh untuk setiap entri masih perlu penyuntingan.

PENTING
JLPT tidak menerbitkan daftar resmi kosakata/kanji untuk tes saat ini. Level pada dataset adalah acuan komunitas, bukan jaminan materi ujian.

LISENSI DAN ATRIBUSI
Data OpenJLPT: CC BY-SA 4.0. Sumber hulu termasuk JMdict/EDRDG, KANJIDIC2, daftar Jonathan Waller, dan Tatoeba.
Atribusi dan ketentuan lengkap: https://github.com/evanclan/OpenJLPT (lihat NOTICE.md dan LICENSE).
Karena data bersifat CC BY-SA, jika Anda menyalin atau mengubah dataset dan mendistribusikannya, ikuti ketentuan atribusi dan ShareAlike yang berlaku.

CARA PASANG KE GITHUB PAGES
1. Buka https://github.com/qbena2679-debug/kanji-jlpt
2. Tab Code > Add file > Upload files.
3. Unggah isi folder hasil ekstrak ZIP ini ke root repo (index.html, manifest, service-worker.js, README, dan folder icons).
4. Jika GitHub bertanya, pilih Replace untuk file yang namanya sama.
5. Commit changes.
6. Pastikan Settings > Pages memakai main / (root).
7. Buka https://qbena2679-debug.github.io/kanji-jlpt/

BUG KUIS
Versi ini menyimpan pilihan sebagai objek kata dan menampilkan `word` serta `reading` secara langsung. Tidak menggunakan indeks array sebagai teks jawaban, sehingga bug jawaban berupa angka diperbaiki.
