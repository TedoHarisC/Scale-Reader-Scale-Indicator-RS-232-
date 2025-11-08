# Scale Reader (RS232) — Web Serial

Aplikasi kecil berbasis web untuk membaca output timbangan (indikator) lewat Web Serial API dan menampilkan nilainya pada UI.

Fitur utama

- Membaca data dari timbangan lewat Web Serial (RS232 via USB-Serial) pada 9600 8N1.
- Menampilkan berat dengan 4 desimal (mis. 0.0000 kg).
- Menangani nilai negatif termasuk minus di depan atau di belakang angka.
- Menampilkan log on-page dan juga menulis raw chunk ke console untuk debugging.
- Tombol "Simulate Input" untuk menguji parsing/logging tanpa perangkat fisik.

Prasyarat

- Browser: Google Chrome atau Microsoft Edge terbaru (Web Serial API).
- Halaman harus diakses dari secure context (https) atau `localhost`. Web Serial tidak bekerja via `file://`.
- Jika tidak punya server, jalankan server lokal sederhana (contoh):

  Windows (cmd) — jika Python terpasang:

```cmd
python -m http.server 8000
```

Kemudian buka: `http://localhost:8000` dan pilih folder proyek.

Atau gunakan ekstensi Live Server di VS Code.

Cara pakai

1. Buka halaman `index.html` dari server lokal atau melalui `http://localhost:8000`.
2. Klik tombol "🔌 Connect to COM5".
   - Browser akan menampilkan dialog untuk memilih port serial. Pilih port USB-Serial timbangan.
   - Setelah izin diberikan, tombol akan berubah ke Disconnect dan log akan menampilkan "Connected successfully!".
3. Saat data datang dari timbangan, Anda akan melihat:
   - Log on-page yang menampilkan raw chunks dan pesan terproses.
   - Tampilan berat di UI (4 desimal) dan informasi waktu.
4. Jika tidak memiliki timbangan, klik tombol "🧪 Simulate Input" untuk mengirim contoh chunk mentah dan memeriksa parsing/logging.

Format data yang didukung

- Aplikasi mencoba untuk menjadi robust terhadap berbagai variasi string yang dikirim indikator, contohnya:
  - `" 123.45 kg"`
  - `"-0.5000"` atau `"0.5000-"` (minus di belakang)
  - `"00123,456 kg"` (koma sebagai pemisah desimal)
- Hasil akhir selalu ditampilkan dengan 4 angka di belakang koma.

Debugging & Troubleshooting

- Console tidak muncul / tidak ada log:
  - Pastikan Anda membuka DevTools pada tab/window yang benar.
  - Pastikan level log di Console tidak disaring (tampilkan Info/Verbose).
  - Pastikan koneksi serial sudah diizinkan (klik Connect dan pilih port).
  - Jika halaman dijalankan via `file://`, Web Serial tidak tersedia — jalankan server lokal.
- Jika tidak terhubung:
  - Pastikan driver USB-Serial terpasang di OS.
  - Pastikan tidak ada aplikasi lain (mis. aplikasi timbangan vendor) yang mengunci port.
- Untuk inspeksi tingkat rendah (byte-level):
  - Saat ini aplikasi men-decode data ke string via TextDecoderStream. Jika perlu, bisa ditambahkan logging byte-level (Uint8Array) sebelum decoding.

Catatan pengembang

- Fungsi parsing (`parseWeight`) melakukan:
  - Normalisasi koma ke titik.
  - Mencari pola angka dengan minus di depan atau minus di belakang.
  - Mengembalikan nilai dengan `toFixed(4)`.
- Raw chunks juga dilog ke on-page log (dengan escapable \r / \n) agar terlihat tanpa membuka DevTools.

Pengembangan lebih lanjut (opsional)

- Toggle UI untuk enable/disable raw logging.
- Tambahan logging byte-level untuk kasus karakter non-UTF8.
- Support format ribuan (menghapus separator ribuan sebelum parsing) jika indikator mengirim format tersebut.

Lisensi
Lisensi: MIT — silakan sesuaikan jika perlu.

Kontak

- Pemilik repo: TedoHarisC

---

Terima kasih sudah menggunakan Scale Reader — beri tahu kalau mau fitur tambahan seperti logging byte-level atau mode export CSV.
