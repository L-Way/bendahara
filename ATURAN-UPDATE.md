# Aturan update Buku Bendahara
1. Catat setiap perubahan di CHANGELOG (index.html, blok `appinfo`) dengan jenis: Fitur, Perbaikan, Peningkatan, Keamanan, atau Lainnya.
2. Hari yang sama dengan entri teratas: tambahkan ke entri itu, versi tidak berubah.
3. Hari berbeda: buat entri baru dan naikkan versi (ada Fitur: 1.0.0 -> 1.1.0; selain itu: 1.0.0 -> 1.0.1; perombakan besar: 2.0.0).
4. Samakan APP.versi, APP.tanggal, dan nama cache di sw.js (`bendahara-v<versi>`).
5. Jangan mengubah, menghapus, atau menutupi tanda pembuat di footer dan skrip g1/g2. Aplikasi akan berhenti berjalan.
