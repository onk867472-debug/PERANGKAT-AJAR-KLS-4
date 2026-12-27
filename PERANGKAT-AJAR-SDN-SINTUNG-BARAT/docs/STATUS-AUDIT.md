# STATUS AUDIT SUMBER DAN PENGEMBANGAN

Tanggal paket: 27 Desember 2026.

## Database yang diverifikasi secara programatis

| Komponen | Semester Ganjil | Semester Genap | Total |
|---|---:|---:|---:|
| Mata pelajaran | 9 | 9 | 9 |
| Tujuan Pembelajaran | 75 | 73 | 148 |
| Unit | 32 | 33 | 65 |
| Rincian pertemuan (`per`) | 133 | 121 | 254 |

Penghitungan dilakukan dari objek database `D` yang tertanam pada file HTML sumber. Skrip `scripts/validate-data.cjs` dapat dijalankan ulang dengan Node.js tanpa dependensi eksternal.

## Fitur yang ditambahkan

- Layout responsif yang menghilangkan penskalaan kanvas tetap 1024 px.
- Menu PROTA dan PROMES dengan rekap berbasis database.
- Generator cetak modul, PROTA, PROMES, daftar TP, unit, dan profil kelas.
- Ekspor CSV untuk PROTA dan PROMES.
- Profil sekolah dan pengelolaan daftar murid lokal.
- Backup/restore JSON untuk modul, profil, data murid, catatan, dan status kerja.
- PWA manifest dan service worker untuk cache offline saat disajikan melalui HTTPS/localhost.
- Workflow GitHub Pages tanpa langkah build dan tanpa secret.

## Batasan yang diketahui

- Belum ada backend/cloud sync, login, atau multi-user.
- Belum ada generator DOCX/XLSX native; PDF menggunakan dialog cetak browser.
- Data siswa tidak disediakan dan tidak dibuat otomatis; guru harus memasukkan data yang benar.
- Distribusi minggu/bulan PROTA/PROMES belum diisi otomatis karena memerlukan kalender efektif dan jadwal sekolah yang disahkan.
- Database CP/TP bawaan perlu diverifikasi substansinya oleh guru terhadap regulasi dan KOSP; skrip hanya memeriksa struktur dan jumlah.
- Komponen bernama P5 pada aplikasi sumber perlu ditinjau untuk kesesuaian istilah/kebijakan profil lulusan pada TP 2026/2027.

## Regulasi yang perlu dijadikan acuan verifikasi

1. Keputusan Kepala BSKAP Nomor 046/H/KR/2025 tentang Capaian Pembelajaran.
2. Keputusan Kepala BKPDM Nomor 020 Tahun 2026 tentang perubahan atas Keputusan 046/H/KR/2025. Pengumuman Kemendikdasmen tanggal 23 Juni 2026 menjelaskan bahwa perubahan tersebut terbatas pada CP Agama dan Budi Pekerti; CP mapel lainnya tetap mengacu pada 046/H/KR/2025.
3. KOSP SDN Sintung Barat, kalender pendidikan Lombok Tengah TP 2026/2027, serta jadwal pelajaran resmi.

## Status uji

- Lolos pemeriksaan sintaks JavaScript untuk lapisan pengembangan.
- Lolos validasi hitungan database: 9 mapel, 148 TP, 65 unit, 254 rincian pertemuan.
- Validasi browser end-to-end tidak dapat diselesaikan pada lingkungan build ini karena navigasi browser otomatis diblokir oleh lingkungan eksekusi. Lakukan uji akhir di Chrome Android dan desktop setelah deployment.
