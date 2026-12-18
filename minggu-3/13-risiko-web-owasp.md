# 13. Tiga cerita tentang keamanan web

**Lab hari ini:** buat rekap (ringkasan) yang hanya memuat jumlah saran, tanpa membagikan isi atau identitas murid.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [tabel kelas](../bahan-lab/kelas.csv). Pilih cara menghitung tanpa menampilkan isi saran di hasil akhir.

<details open name="sesi-13">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: meja administrasi sekolah

Petugas menerima formulir dari murid. Ia harus memastikan siapa yang berhak mengambil rapor dan mencatat isi formulir sesuai kegunaannya. Tulisan di kolom nama tidak mengubah aturan kerja petugas.

## 2. Inti keamanan aplikasi web

- **OWASP** adalah organisasi yang menerbitkan panduan keamanan aplikasi. Panduan **Top 10:2025** mengelompokkan risiko aplikasi web dengan label seperti A01. Kali ini kita memakai dua kelompok.
- **A01, kesalahan hak akses:** aplikasi tidak membatasi tindakan sesuai izin pengguna.
- **A05, injection:** masukan yang seharusnya berupa data dianggap sebagai instruksi.
- **Basis data** menyimpan informasi. **Browser** menampilkan halaman dan bisa menjalankan instruksi program yang disebut skrip.

**Pindai cepat:** cari nomor kelompok OWASP untuk kesalahan hak akses.

## 3. Temukan pola: dua murid sama-sama mengetik

Di portal sekolah, Nara mengetik nama untuk disimpan di daftar murid. Dita mengetik komentar untuk dibaca teman. Tim sekolah ingin nama tetap dicatat sebagai data dan komentar tetap tampil sebagai teks biasa.

Kedua isian berasal dari papan ketik. Apa persamaan tujuan perlindungannya? Buat aturan untuk membedakan bagian yang perlu dilindungi berdasarkan **ke mana tulisan itu pergi**.

**Jawab dulu:** `13.3 | Persamaan: ... | Nama diproses oleh ... | Komentar tampil di ... | Aturan: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** A01.

Keduanya harus tetap menjadi data. Lihat pekerjaan berikutnya: nama diproses saat penyimpanan di basis data, sedangkan komentar ditampilkan di browser pembaca. Teks yang sama bisa melewati kedua tahap. Setiap tahap membutuhkan perlindungan sesuai tujuannya.

| Kelompok | Pertanyaan untuk memahami masalahnya |
| --- | --- |
| A01 - *Broken Access Control* (kesalahan pembatasan akses) | Apakah orang ini berhak membaca atau mengubah data tersebut? |
| A05 - *Injection* (data dianggap perintah) | Apakah aplikasi memperlakukan tulisan pengguna sebagai data biasa seperti yang dimaksud? |

### Mengapa SQLi dan XSS sama-sama masuk A05?

- **SQL Injection (SQLi).** Basis data adalah tempat aplikasi menyimpan informasi. SQL adalah bahasa untuk memberi perintah kepada sistem basis data. Aplikasi perlu memisahkan perintah yang sudah ditentukan dari isian seperti nama Nara. Dengan begitu, nama tetap menjadi data.
- **Cross-Site Scripting (XSS).** Browser bisa menampilkan tulisan sekaligus menjalankan instruksi program yang disebut skrip. Di kolom komentar teks biasa, tulisan murid seharusnya hanya dibaca. Aplikasi harus menampilkannya sebagai teks agar browser tidak memperlakukannya sebagai skrip.

Saat memilih, lihat **siapa yang memproses isian**: sistem basis data atau browser pembaca. Kalau yang dinilai justru hak orang untuk membuka data, gunakan aturan izin dari sesi 05.

<details>
<summary>Pendalaman opsional: contoh memilih perlindungan</summary>

### Contoh dikerjakan

Sebelum mengizinkan perubahan jadwal, server memastikan pengguna adalah guru yang bertugas mengatur jadwal.

1. Petunjuknya adalah peran guru dan izin mengubah jadwal. Tidak ada persoalan tentang cara tulisan diproses.
2. Keputusan ini menjaga jadwal agar tidak bisa diubah sembarang pengguna.

> Contoh jawaban: Perlindungan hak akses (A01). Server memeriksa siapa yang berwenang, sehingga hanya petugas yang ditunjuk bisa mengubah jadwal.

</details>

</details>

</details>

<details name="sesi-13">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: tiga keputusan desain

**Tanpa melihat catatan**, hubungkan tiga keputusan portal rekaan dengan risiko yang dicegah: **kesalahan hak akses**, **SQLi**, atau **XSS**. Gunakan setiap pilihan satu kali. Cukup gunakan cerita, tanpa mencoba apa pun di situs.

1. Server memeriksa izin sebelum memberikan rapor kepada pengguna.
2. Saat menyimpan nama murid, aplikasi memisahkan nilai isian dari perintah basis data.
3. Kolom komentar biasa menampilkan tulisan murid sebagai teks, bukan program.

**Jawab dulu** dengan satu petunjuk dan bagian yang dijaga:

```text
13.4
1. Risiko: ... | Petunjuk: ... | Yang dijaga: ...
2. Risiko: ... | Petunjuk: ... | Yang dijaga: ...
3. Risiko: ... | Petunjuk: ... | Yang dijaga: ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **Kesalahan hak akses (A01).** Petunjuknya pemeriksaan izin penerima. Yang dijaga adalah kerahasiaan rapor agar hanya orang yang berhak bisa melihatnya.
2. **SQLi (A05).** Petunjuknya pemisahan isian nama dari perintah basis data. Yang dijaga adalah proses penyimpanan: sistem mencatat nama sesuai tujuan aplikasi.
3. **XSS (A05).** Petunjuknya komentar ditampilkan sebagai teks. Yang dijaga adalah browser pembaca agar hanya menampilkan isi komentar, tanpa menjalankannya sebagai instruksi.

Jika kamu hanya menulis A05 untuk nomor 2 dan 3, kelompoknya sudah benar. Lengkapi dengan bagian yang memproses data agar perbedaan keduanya terlihat.

</details>

</details>

<details name="sesi-13">
<summary>Tahap 5 | Lab praktik: buat rekap kotak saran</summary>

## 5. Lab praktik: hanya jumlah saran

**Analisis:** guru berhak membaca isi kotak saran. Ketua kelas hanya perlu jumlahnya. Prediksi apakah jumlah saran pasti sama dengan jumlah murid.

**Praktik di Kali:** cari posisi kolom `Saran`. Hitung jumlah murid, lalu hitung berapa baris yang berisi saran. Jangan memasukkan judul kolom atau menghitung isian kosong. Simpan kedua angka secara terpisah agar jumlahnya tidak tertukar.

<details>
<summary>Petunjuk | Hitung tanpa mencetak isi kotak saran</summary>

Di terminal dari `bahan-lab`, jalankan setiap baris utuh. Dengan begitu, yang terlihat di layar hanya judul kolom dan hasil hitungan.

```bash
head -n 1 kelas.csv
tail -n +2 kelas.csv | wc -l
tail -n +2 kelas.csv | cut -d, -f4 | grep -c '[^[:space:]]'
```

**Arti tiap baris:**

1. `head -n 1` menampilkan satu baris pertama `kelas.csv`. Cari nomor kolom `Saran` dari kiri.
2. `tail -n +2` membaca **mulai baris kedua** sampai akhir. Tanda `+` membuat judul terlewati. `|` meneruskan hasil ke `wc -l` (huruf L kecil), yang menghitung tanda akhir baris. Di tabel ini setiap baris murid punya satu tanda itu.
3. `tail -n +2` melewati judul lagi. `cut -d, -f4` memakai koma sebagai pemisah dan mengambil kolom 4. `grep -c` menghitung baris yang cocok tanpa mencetak isinya.

Baca pola `'[^[:space:]]'` sebagai "ada sedikitnya satu karakter selain spasi, tab, atau karakter kosong sejenis". Di dalam kurung siku ini, `^` berarti **selain**. Jadi isian kosong atau berisi spasi saja tidak terhitung.

</details>

**Kreasi:** buat satu baris rekap untuk ketua kelas di tab baru. Gunakan hasil hitungan yang sesuai, lalu pastikan tidak ada nama, nilai, atau kutipan saran. Bedakan keputusan siapa yang berhak membaca dari cara aplikasi memperlakukan teks.

**Bukti praktik:** `13.5 | Jumlah baris: ... | Jumlah saran: ... | Rekap: ... | Yang tetap harus dijaga oleh aplikasi: ...`

Sebelum mengecek, tandai alasanmu membedakan izin dan cara mengolah saran: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika judul ikut terhitung, periksa tanda `+` pada `tail -n +2`. Jika semua murid terhitung sebagai pemberi saran, pastikan `cut` memilih kolom `Saran` sebelum dihitung. Jika isi saran malah tercetak, jangan salin hasil itu ke rekap. Periksa opsi `-c` pada `grep`.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** dari tiga perintah:

```text
Murid,Nilai,Diterima,Saran
4
3
```

**Cara membaca:** judul menunjukkan `Saran` di kolom keempat. Angka `4` menghitung semua baris murid. Angka `3` menghitung baris dengan saran yang terisi. Selisih satu berarti ada satu baris tanpa saran.

**Berhasil jika** kamu bisa menulis "Saran masuk: 3" tanpa nama, nilai atau isi saran. Rekap terbatas melatih prinsip izin minimum (A01), tetapi tidak mengatur izin berkas sumber atau menguji keamanan situs.

**Praktik:** server memeriksa peran sebelum memberikan isi atau hanya jumlah. Aplikasi memisahkan isi saran dari perintah penyimpanan. Halaman guru menampilkan saran sebagai teks biasa, bukan instruksi untuk browser.

</details>

**Tantangan mandiri:** guru hanya ingin menghitung saran dari murid yang **sudah** menerima rapor. Ganti langkah melewati judul dengan penyaringan status `Ya`. Pertahankan pemilihan kolom saran dan hitungan isian yang tidak kosong. Tampilkan angka saja.

<details>
<summary>Cek tantangan mandiri</summary>

`grep ',Ya,' kelas.csv | cut -d, -f4 | grep -c '[^[:space:]]'` menghasilkan `1`. `grep` pertama memilih baris berstatus `Ya`. Setiap `|` meneruskan hasil. `cut` mengambil kolom keempat yang dipisahkan koma, lalu `grep -c` menghitung isian yang mengandung karakter selain spasi atau sejenisnya. Ada dua penerima, tetapi hanya satu saran terisi di kelompok itu.

</details>

</details>

<details name="sesi-13">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: hafal nomor atau paham alasannya?

Coba tutup nomor kelompok OWASP dalam jawabanmu. Apakah kamu masih bisa menjelaskan mengapa ketua kelas hanya boleh melihat jumlah dan mengapa saran harus tetap berupa teks? Temukan bagian yang paling sulit kamu jelaskan.

**Jawab dulu:** `13.6 | Tadi saya ... | Tanpa nomor saya bisa menjelaskan ... | Yang perlu saya latih: ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya ragu karena lupa nomor kelompoknya. Ternyata saya bisa membedakan siapa yang boleh membaca dan bagaimana tulisan diproses. Saya perlu melatih istilahnya, bukan mengulang seluruh cerita."

</details>

</details>

<details name="sesi-13">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: fokus pada satu bagian yang sulit

Pilih bagian dari refleksimu. Jadwalkan latihan menjelaskan satu perlindungan kepada teman imajiner dalam satu kalimat sederhana. Gunakan kotak saran rekaan saja.

**Rencanaku:** `13.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sebelum sesi 14, saya akan menjelaskan alasan membatasi tampilan ketua kelas lalu menyebut kelompoknya. Jika lupa istilahnya, saya cek satu baris inti saja setelah mencoba."

</details>

</details>

Rujukan: [R21 - OWASP Top 10:2025](https://top10.owasp.org/2025/).

[Sebelumnya](./12-cookie-dan-sesi.md) | [Daftar sesi](../README.md) | [Lanjut ke 14: Enkripsi dan hash](./14-enkripsi-dan-hash.md)
