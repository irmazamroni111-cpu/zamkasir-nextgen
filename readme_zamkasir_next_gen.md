# 🛒 ZAMKASIR Next-Gen

**ZAMKASIR Next-Gen** adalah aplikasi Kasir (POS) UMKM & Toko Sembako modern berbasis web (*single-file HTML*) yang ringan, cepat, tanpa biaya server bulanan, dan mendukung penyimpanan otomatis ke **Google Sheets** milik sendiri.

---

## ✨ Fitur Unggulan

- **Transaksi Kasir Cepat:** Pencarian produk, filter kategori, suara *beep* kasir (Web Audio API), serta **Scan Barcode** langsung dari kamera HP/webcam maupun input manual.
- **Pembayaran Fleksibel & Buku Kasbon:** Mendukung **Tunai** (hitung kembalian otomatis + tombol pecahan cepat), **QRIS**, **Transfer**, dan **Kasbon/Piutang** lengkap dengan tombol **Tagih WA** sopan & **Tandai Lunas**.
- **Print View (Preview Nota) & Kirim WA:**
  - Pratinjau struk thermal **58mm / 80mm** *real-time*.
  - Cetak langsung lewat **Browser** maupun **Printer Thermal Bluetooth (ESC/POS)**.
  - **Download Nota PDF (`jsPDF`)** & **TXT**.
  - Kirim nota rapi langsung ke **WhatsApp** pelanggan (`wa.me`).
- **Laporan & Analitik:** Grafik penjualan 7 hari terakhir (Chart.js), daftar produk terlaris, ringkasan omzet harian, serta **Export CSV (Excel)**.
- **Integrasi Google Sheets (`Code.gs`):** Sinkronisasi seluruh data **Transaksi** dan **Produk** langsung ke Google Drive Anda sendiri tanpa biaya berlangganan bulanan.
- **Backup & Restore JSON:** Pindahkan atau cadangkan seluruh data toko kapan saja dengan aman.
- **Mode Gelap / Terang (Dark / Light Mode):** Tampilan modern dengan efek *glassmorphism* yang nyaman di mata di layar HP, tablet, maupun laptop.

---

## 🚀 Cara Pasang Backend Google Sheets (`Code.gs`)

1. Buat **Google Sheets** baru di Google Drive Anda.
2. Klik menu **Ekstensi** → **Apps Script**.
3. Hapus semua kode bawaan, lalu *copy-paste* isi file **`Code.gs`**.
4. Klik **Terapkan (Deploy)** → **Deployment baru (New deployment)**.
5. Pilih jenis: **Aplikasi Web (Web app)**.
   - **Jalankan sebagai:** Saya (*Me*)
   - **Yang memiliki akses:** Siapa saja (*Anyone*)
6. Klik **Terapkan**, beri izin akses, lalu salin **URL Web App** yang muncul.
7. Buka **ZAMKASIR Next-Gen** → tab **Pengaturan** → tempel URL tersebut di kolom **URL Web App Google Apps Script**, lalu klik **☁️ Sinkronkan ke Google Sheets**.

---

## 🌐 Cara Deploy Online (GitHub Pages)

1. Ubah nama file `zamkasir-nextgen.html` menjadi **`index.html`**.
2. Upload **`index.html`** dan **`README.md`** ke repository GitHub Anda (pilih **Public**).
3. Masuk ke tab **Settings** → **Pages**.
4. Pada bagian **Build and deployment → Source**, pilih **Deploy from a branch** → pilih branch **`main`** dan folder **`/(root)`** → klik **Save**.
5. Tunggu 1–2 menit, link online aplikasi Anda siap digunakan di:
   ```text
   https://USERNAME-ANDA.github.io/NAMA-REPO/
   ```

---

## 📱 Cara Pasang Seperti Aplikasi HP

1. Buka link GitHub Pages Anda di browser **Google Chrome (Android)**.
2. Ketuk ikon **titik tiga (⋮)** di pojok kanan atas.
3. Pilih **Tambahkan ke layar utama (Add to Home screen)**.
4. Ikon **ZAMKASIR** akan muncul di layar utama HP Anda dan siap dipakai seperti aplikasi native.

---

## 🛠️ Teknologi yang Digunakan

- **HTML5, Tailwind CSS & Vanilla JavaScript** (Single-file, super ringan)
- **Google Apps Script & Google Sheets** (Backend gratis)
- **Web Bluetooth API (ESC/POS)** (Cetak thermal tanpa kabel)
- **Chart.js**, **HTML5-QRCode**, & **jsPDF**