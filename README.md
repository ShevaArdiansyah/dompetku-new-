Dompetku - Aplikasi Web Pembayaran Tagihan Multi-Layanan & Pengisian Pulsa (E-Wallet Simulator)

Dompetku adalah aplikasi web frontend (Single Page Application - SPA) yang menyimulasikan proses pembayaran berbagai tagihan rutin masyarakat serta pengisian pulsa/paket data secara real-time. Aplikasi ini didesain khusus dengan pendekatan Mobile-First / Responsive Desktop menggunakan warna hijau-teal premium yang memberikan kesan finansial modern, tepercaya, aman, dan sangat interaktif.

Proyek ini dibuat untuk memenuhi tugas mata kuliah Frontend Development (View Layer).
👤 Identitas Pengembang
Nama : Sheva Ardiansyah
NIM  : 221011450254
Fokus Optimasi: NIM Genap - Fokus mempercantik tampilan seluler (Mobile-First Design), interaktivitas mikro, transisi mulus, dan optimalisasi navigasi sentuh.

🚀 Fitur Utama yang Diimplementasikan
Aplikasi ini sepenuhnya berjalan di sisi klien (client-side) tanpa memerlukan server backend nyata, namun dikemas dengan alur transaksi yang sangat realistis:

1. State Management & Persistence (LocalStorage)
Seluruh data sisa saldo dompet, modifikasi nama profil, NIM pengguna, hingga riwayat transaksi disimpan secara otomatis di browser menggunakan localStorage. Data tidak akan hilang meskipun halaman di-refresh.

2. Dashboard / Beranda
Ringkasan Saldo: Menampilkan saldo utama pengguna secara dinamis.
Isi Saldo (Top-Up) Kustom: Menyediakan tombol modal pop-up interaktif untuk pengisian saldo instan (dari Rp20.000 hingga Rp1.000.000) serta kolom pengisian saldo kustom dengan format rupiah otomatis (real-time formatting).
Slider Promo Berputar: Menampilkan iklan promo diskon SPP dan tagihan secara otomatis dengan efek transisi memudar (cross-fade).
Layanan Quick Access: Tombol jalan pintas ke menu pembayaran (PLN, PDAM, Internet, Seminar, SPP, Pulsa).

3. Layanan Pembayaran Tagihan Umum (PLN, PDAM, Internet, Seminar)
Validasi Masukan: Memastikan panjang ID Pelanggan tepat (12 digit untuk PLN, 8 digit untuk PDAM, 10 digit untuk Internet).
Form Cek Tagihan Realistis: Menampilkan detail nama pelanggan simulasi, denda, tagihan pokok, dan periode tagihan dari database dummy internal dengan efek pemuatan (skeleton loading state).
Multi-Metode Pembayaran:
Virtual Account (VA): Menampilkan pilihan sub-bank terintegrasi (BCA, Mandiri, BNI, BRI, CIMB, Permata Bank).
QRIS Standar Nasional: Papan kode QRIS ultra-realistis berstandar PJP (Penyelenggara Jasa Pembayaran) nasional lengkap dengan logo GPN, nomor ID merchant NMID, dan penghitung mundur waktu bayar (5 menit).
Gerai Minimarket/Teller: Simulasi pembayaran fisik via Indomaret, Alfamart, atau Kantor Pos.

4. Portal Biaya Kuliah / SPP (Fitur Unggulan)
Validasi NIM Akademik: Verifikasi format NIM untuk menarik daftar tagihan semester.
Daftar Tagihan Multi-Checkbox: Mahasiswa dapat memilih beberapa cicilan sekaligus dalam satu semester. Total biaya otomatis dikalkulasi secara real-time.
Pencarian via Kode Tagihan: Menginput kode khusus 986248962486438 langsung mendeteksi tagihan UTS atas nama Anda.

5. Pengisian Pulsa & Paket Data Instan
Auto Operator Detection: Sistem otomatis mendeteksi provider seluler (Telkomsel, Indosat, XL, Tri, Smartfren, Axis) berdasarkan awalan nomor HP (prefix 08xx).
Pilihan Nominal & Paket Data: Grid visual modern untuk menentukan besar nominal pulsa atau paket data bulanan populer.

6. Riwayat Transaksi & Diagram Bulat Pengeluaran (Analitik)
Doughnut Chart (Chart.js): Menyajikan grafik lingkaran interaktif yang mengategorikan pengeluaran keuangan secara otomatis (PLN, PDAM, Internet, SPP, Pulsa).
Aturan Potong Saldo Akurat: Setiap transaksi berhasil akan otomatis memotong Saldo Dompetku Anda dan memperbarui warna sektor diagram lingkaran secara instan.
Fitur Sapu Bersih (Reset): Tombol konfirmasi kustom untuk mengosongkan semua riwayat simulasi dan mengembalikan saldo ke saldo awal (Rp1.500.000).

7. Bukti Transaksi (Cetak Struk & Ekspor PDF)
Download PDF Resmi: Menggunakan pustaka html2pdf.js untuk mengunduh struk digital sah berformat PDF beresolusi tinggi langsung ke penyimpanan lokal komputer atau HP Anda.
Cetak Fisik Kompatibel: Mendukung pencetakan langsung lewat printer menggunakan media query CSS khusus @media print sehingga hanya visualisasi struk kertas saja yang dicetak.

8. Fitur Tambahan & Desain Interaktif
Efek Coin Blast: Animasi partikel koin emas memantul di layar setiap kali transaksi top-up atau pembayaran berhasil diselesaikan.
Dark / Light Mode Toggle: Transisi gelap/terang di seluruh komponen, kartu, masukan teks, hingga navigasi bawah secara halus.
Ubah Profil Kustom: Form interaktif untuk mengubah nama dan NIM simulasi Anda pada profil yang menggunakan ilustrasi foto pria profesional.
🛠️ Teknologi yang Digunakan
HTML5 & CSS3 (Kustom properties)
Tailwind CSS (v3) via Play CDN
Vanilla JavaScript (ES6+) - DOM Manipulation, LocalStorage, Event Listeners
Font Awesome 6 - Pustaka Ikon Grafis
Chart.js via CDN - Visualisasi Grafik Diagram Lingkaran
html2pdf.js via CDN - Ekspor Struk Pembayaran ke Dokumen PDF

📂 Cara Menjalankan Aplikasi
Aplikasi ini dikembangkan dalam bentuk file tunggal (Single File Mandate) sehingga sangat praktis untuk dijalankan tanpa perlu proses kompilasi atau instalasi server lokal (Zero-Configuration):
Unduh atau salin seluruh isi berkas index.html.
Klik dua kali (double click) pada berkas index.html untuk membukanya langsung di peramban web (browser) favorit Anda (Chrome, Edge, Safari, Firefox).
Untuk tampilan terbaik sesuai tema optimasi NIM Genap, klik kanan di halaman browser, pilih Inspect Element, lalu aktifkan Toggle Device Toolbar (pilih ukuran layar Mobile seperti iPhone atau Samsung Galaxy).

💡 Kredensial Data Simulasi (Gunakan untuk Uji Coba)
Gunakan data di bawah ini untuk menguji fungsionalitas aplikasi di form input:
A. Layanan Listrik PLN (Input 12 digit)

221011450254 - Sheva Ardiansyah (NIM Anda)
123456789012 - Aditya Pratama
112233445566 - Budi Santoso

B. Layanan Air PDAM (Input 8 digit)
12345678 - Eko Prasetyo
87654321 - Fanya Aurelia

C. Layanan Internet Kabel (Input 10 digit)
9876543210 - Indah Permata
1029384756 - Hendra Wijaya

D. Layanan Seminar & Event (Input Alphanumeric)
SEM-DEV-2026 - Frontend Masterclass 2026
SEM-AI-NEXT - Generative AI Hackathon

E. Portal SPP Akademik (Input 12 digit)
221011450254 - Sheva Ardiansyah (Menampilkan 8 Cicilan)
221011450255 - Rian Hidayat

F. Pulsa & Data (Input Nomor HP)
Ketik nomor berawalan 0812 atau 0813 (Mendeteksi Telkomsel)
Ketik nomor berawalan 0857 atau 0856 (Mendeteksi Indosat)
Ketik nomor berawalan 0877 atau 0878 (Mendeteksi XL Axiata)

📸 Demo Aplikasi
(Ganti tautan di bawah ini dengan gambar screenshot proyek Anda)
Tampilan Mobile (Beranda & QRIS): https://link-ke-screenshot-mobile.png
Tampilan Riwayat & Chart Pengeluaran: https://link-ke-screenshot-chart.png
Bukti Struk Pembayaran PDF: https://link-ke-screenshot-struk.png