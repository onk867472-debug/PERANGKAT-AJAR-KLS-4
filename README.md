# PERANGKAT AJAR SDN SINTUNG BARAT — KELAS IV

**Ultimate Professional Edition | Kurikulum Merdeka | Fase B | TP 2026/2027**

Aplikasi statis/PWA yang mempertahankan database pembelajaran dari file HTML sumber dan menambahkan tata letak responsif, PROTA, PROMES, generator cetak, audit struktur data, profil kelas, daftar murid, backup, dan restore.

## Identitas awal

- Sekolah: SDN Sintung Barat
- Guru: Hurman
- Kelas/Fase: IV / B
- Tahun pelajaran: 2026/2027
- Semester: Ganjil dan Genap
- Bahasa Inggris: 2 JP (sesuai informasi sekolah; verifikasi dengan KOSP/jadwal resmi)
- Kepala sekolah: H. Sarwi, S.Pd. (dapat diedit)

## Database sumber yang dipertahankan

- 9 mata pelajaran.
- Semester ganjil: 75 TP dan 32 unit.
- Semester genap: 73 TP dan 33 unit.
- Total: 148 TP dan 65 unit.
- 254 rincian pertemuan (133 ganjil dan 121 genap), dihitung dari properti `per` setiap unit.

File `index.html` memuat database asli dan aplikasi dasar. `assets/js/ultimate.js` merupakan lapisan fitur tambahan; `assets/css/ultimate.css` memperbaiki tampilan responsif. Jangan menghapus blok data `const D` saat mengembangkan aplikasi.

## Menjalankan aplikasi

### Lokal
Buka `index.html` melalui browser. Fungsi inti dapat digunakan secara lokal. Untuk mengaktifkan PWA/offline cache, jalankan melalui server HTTPS atau localhost (service worker tidak berjalan pada `file://`).

### GitHub Pages
1. Buat repository GitHub baru.
2. Unggah seluruh isi folder ini ke root repository (bukan folder pembungkus tambahan).
3. Pastikan branch bernama `main`.
4. Buka **Settings → Pages** dan pilih **GitHub Actions** sebagai Build and deployment source.
5. Buka tab **Actions**, jalankan workflow bila belum berjalan otomatis.
6. Setelah workflow berhasil, alamat Pages akan tampil pada halaman deployment.

Workflow: `.github/workflows/deploy.yml`. Tidak membutuhkan npm, Node build, Supabase, atau secret untuk mode offline.

## Fitur

- Dashboard dan editor 13 komponen perangkat ajar dari aplikasi sumber.
- Database CP/TP/unit/pertemuan untuk dua semester.
- Pemilihan mapel, TP, dan unit.
- PROTA: rekap TP dan JP dari database.
- PROMES: pemetaan TP dan unit per semester; kolom waktu pelaksanaan sengaja dibiarkan untuk kalender efektif sekolah.
- Generator cetak modul, PROTA, PROMES, daftar TP, unit, dan profil kelas.
- Ekspor CSV.
- Profil sekolah dan daftar murid lokal.
- Backup/restore JSON.
- PWA dan cache offline setelah aplikasi dibuka melalui HTTPS.

## Catatan penting dan batasan

1. Konten CP yang tertanam pada sumber adalah data aplikasi, bukan otomatis bukti salinan resmi. Guru wajib memverifikasi redaksi terhadap keputusan dan lampiran resmi.
2. Untuk TP 2026/2027, rujukan CP yang ditemukan mencakup Keputusan Kepala BSKAP Nomor 046/H/KR/2025 serta perubahan CP Agama dan Budi Pekerti melalui Keputusan Kepala BKPDM Nomor 020 Tahun 2026. Periksa dokumen resmi sebelum menetapkan perangkat.
3. Kalender efektif, distribusi minggu/bulan, dan jadwal Bahasa Inggris harus mengikuti KOSP, kalender pendidikan Lombok Tengah, serta jadwal sekolah.
4. Penyimpanan pada versi ini masih lokal di browser. Tidak ada sinkronisasi cloud atau autentikasi multi-pengguna.
5. Ekspor PDF dilakukan melalui dialog cetak browser dengan memilih “Simpan sebagai PDF”. Ekspor DOCX native belum disediakan.
6. Data murid jangan diisi dengan data fiktif. Lindungi file backup karena dapat berisi informasi pribadi.
7. Fitur audit memeriksa struktur/kelengkapan dasar, bukan mengesahkan keakuratan pedagogis semua materi.

## Pengembangan lanjutan

- Integrasi backend cloud (misalnya Supabase) dengan autentikasi dan Row Level Security.
- Generator DOCX/XLSX native.
- Pengelolaan nilai dan analisis asesmen berbasis data murid yang sah.
- Sinkronisasi kalender efektif setelah kalender resmi sekolah tersedia.
- Pengujian lintas perangkat Android dan desktop.

## Sumber regulasi untuk verifikasi

- Keputusan Kepala BSKAP Nomor 046/H/KR/2025.
- Keputusan Kepala BKPDM Nomor 020 Tahun 2026 (perubahan terbatas pada CP Agama dan Budi Pekerti).
- KOSP SDN Sintung Barat dan Kalender Pendidikan Lombok Tengah TP 2026/2027.
