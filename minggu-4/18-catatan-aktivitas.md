# 18. Membaca catatan aktivitas

**Lab hari ini:** urutkan catatan aktivitas yang acak dan buat laporan dari dua kejadian yang tidak dikenali.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [riwayat rekaan](../bahan-lab/riwayat.csv), kasus A. Pilih alat sendiri untuk mengurutkan data dan menulis laporan lokal.

<details open name="sesi-18">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: buku tamu perpustakaan

Buku tamu mencatat waktu dan kegiatan. Kalau satu baris berbunyi "07.15, meminjam buku", kamu tahu kapan peminjaman terjadi. Untuk tahu siapa peminjamnya, kamu masih perlu keterangan lain.

## 2. Inti catatan aktivitas

- **Log** adalah catatan kejadian yang dibuat sistem. Satu baris bisa memuat waktu, kegiatan, dan hasilnya.
- **Login berhasil** berarti layanan memberi akses. **Login gagal** berarti percobaan itu tidak berhasil.
- **Monitoring** berarti memantau kejadian yang tercatat. **Peringatan** meminta kita memeriksa suatu kejadian.
- **Email pemulihan** bisa membantu pemilik mendapatkan kembali akses ke akun.

**Pindai cepat:** temukan nama catatan kejadian yang dibuat sistem.

## 3. Temukan pola: peringatan yang sama

Dua kali aplikasi resmi Nara menampilkan "Login berhasil dari perangkat baru".

| Waktu | Yang diingat Nara |
| --- | --- |
| Senin, 07.00 | Nara baru saja masuk dari HP barunya. |
| Rabu, 19.00 | Nara tidak sedang masuk dan tidak memakai perangkat baru lain. |

Kejadian mana yang lebih mendesak untuk diperiksa? Dari dua contoh ini, buat aturan untuk menilai peringatan. Apakah kamu sudah bisa menyebut siapa yang masuk pada hari Rabu?

**Jawab dulu:** `18.3 | Saya dahulukan ... karena ... | Saya bandingkan ... dengan ... | Yang belum diketahui: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** log.

Periksa kejadian Rabu lebih dulu lewat layanan resmi. Kegiatan Senin cocok dengan waktu Nara memakai HP baru. Untuk Rabu, Nara belum punya penjelasan. Log menyebut akses berhasil, tetapi tidak menyebut siapa yang memegang perangkat.

<details>
<summary>Pendalaman opsional: cara membaca satu baris log</summary>

### Membaca satu baris log

| Bagian | Yang perlu diperhatikan |
| --- | --- |
| Waktu | Kapan kejadian berlangsung? Urutkan berdasarkan jam dan menit jika semua terjadi pada hari dan zona waktu yang sama. |
| Kegiatan | Apakah seseorang mencoba masuk, atau ada perubahan pengaturan? |
| Hasil | "Login berhasil" berarti akses diberikan. "Login gagal" berarti percobaan tersebut tidak berhasil. |
| Keterangan pemilik | Apakah pemilik mengingat kegiatan itu? Ini informasi tambahan, bukan tebakan tentang siapa pelakunya. |

Jika email pemulihan berubah tanpa diminta, segera periksa lewat layanan resmi. Nara bisa kesulitan mendapatkan kembali akses bila alamat itu bukan lagi miliknya.

### Contoh dikerjakan

Baris catatan berbunyi `06.45 | Login gagal`. Nara ingat salah mengetik sandi pukul 06.45, lalu berhasil masuk pukul 06.46.

1. Catat faktanya: ada satu login gagal pukul 06.45.
2. Bandingkan dengan keterangan Nara: waktunya sesuai dengan kesalahan yang ia ingat.
3. Jangan menulis "orang asing berhasil masuk". Baris itu tidak mengatakan siapa yang mencoba, dan hasilnya justru gagal.

> Contoh jawaban: Pukul 06.45 ada login gagal yang Nara kenali. Catatan ini saja belum menunjukkan orang lain berhasil masuk.

</details>

</details>

</details>

<details name="sesi-18">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: susun tiga kejadian

Nara membuka riwayat keamanan melalui aplikasi resmi. Semua kejadian rekaan ini terjadi pada hari dan zona waktu yang sama. Nara hanya mengingat masuk lewat HP pukul 07.30. Ia tidak memakai perangkat baru dan tidak meminta perubahan pengaturan.

| Waktu | Catatan |
| --- | --- |
| 08.14 | Alamat email pemulihan berhasil diubah. |
| 07.30 | Login berhasil dari HP yang biasa digunakan. |
| 08.10 | Login berhasil dari perangkat baru. |

**Tanpa melihat catatan**, urutkan waktunya. Tandai kejadian yang Nara kenali dan dua yang perlu diperiksa. Jelaskan mengapa perubahan pengaturan perlu segera ditangani.

**Jawab dulu:**

```text
18.4
Urutan: ... > ... > ...
Dikenali: ... | Perlu dicek: ... dan ...
Perubahan itu mendesak karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **07.30 > 08.10 > 08.14.** Bandingkan jam lebih dulu. Dalam jam 08, menit ke-10 mendahului menit ke-14.
2. Nara mengenali login dari HP biasa pukul 07.30. Ia tidak mengenali login berhasil dari perangkat baru pukul 08.10 dan perubahan email pemulihan pukul 08.14. Jika alamat pemulihan tidak lagi dikuasai Nara, ia bisa kesulitan mendapatkan kembali akun.

</details>

</details>

<details name="sesi-18">
<summary>Tahap 5 | Lab praktik: susun urutan dari log</summary>

## 5. Lab praktik: melapor tanpa menuduh

**Analisis:** buka [riwayat rekaan](../bahan-lab/riwayat.csv). Kasus A dan B berbeda. Untuk kasus A, Nara hanya mengenali login dari HP biasa. Temannya menduga seorang murid di kelas melakukan kegiatan lain. Duga apakah urutan waktu cukup untuk mengetahui siapa yang melakukannya. Periksa apa saja yang dicatat tabel.

`Terjadi` adalah jam ketika kegiatan berlangsung. `Diketahui` adalah jam ketika Nara mengetahuinya. Keduanya bisa berbeda. Urutan kejadian dari yang paling awal sampai yang paling akhir disebut **kronologi**.

**Praktik mandiri di Kali:** pisahkan kasus A tanpa mengubah berkas sumber. Tampilkan jam kejadian, kegiatan dan hasil. Catat baris pertama, urutkan dari kejadian paling awal, lalu periksa apa yang berpindah. Gunakan kolom `Terjadi`, bukan `Diketahui`.

<details>
<summary>Petunjuk jika buntu | Urutkan sebelum memilih kolom</summary>

Di terminal dari `bahan-lab`, bandingkan urutan asli dengan urutan berdasarkan jam kejadian.

```bash
head -n 1 riwayat.csv
grep '^A,' riwayat.csv | cut -d, -f2,4,5
grep '^A,' riwayat.csv | sort -t, -k2,2 | cut -d, -f2,4,5
```

**Arti tiap baris:**

1. `head -n 1` menampilkan baris pertama `riwayat.csv`. Cari posisi kolom `Terjadi` dan `Diketahui` agar kedua jam tidak tertukar.
2. `grep '^A,'` mengambil baris yang dimulai (`^`) dengan `A,`, yaitu kasus A. `|` meneruskan hasil ke `cut`. `-d,` memakai koma sebagai pemisah dan `-f2,4,5` menampilkan jam kejadian, kegiatan, dan hasil. Urutannya masih seperti di berkas.
3. `grep` memilih kasus A lagi. Kali ini `sort` mengurutkan baris sebelum `cut` memilih kolom yang sama. `-t,` memberi tahu `sort` bahwa pemisahnya koma. `-k2,2` berarti mulai dan akhiri pembandingan di kolom 2 saja (`Terjadi`).

Kalau kamu memotong kolom sebelum mengurutkan, nomor kolom bisa berubah. Cek judulnya lagi.

</details>

**Kreasi:** tandai baris yang Nara kenali di catatanmu. Gunakan dua baris lainnya untuk menulis laporan dua kalimat tanpa menuduh seseorang. Simpan di berkas baru di Home. Jangan kirim laporan sungguhan.

**Bukti praktik:**

```text
18.5
Baris pertama sebelum/sesudah diurutkan: ... / ...
Batas bukti: ...
Laporan: Saya tidak mengenali ... pukul ... dan ... pukul ...
Mohon bantu ...
```

Sebelum mengecek, tandai keyakinanmu bahwa laporanmu hanya memuat fakta dan permintaan bantuan: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika catatan kasus B ikut muncul, cek huruf A, tanda `^` dan koma di awal pola. Jika justru kegiatan yang tersusun menurut abjad, periksa apakah `sort` dijalankan sebelum `cut`. Nomor kolom berubah setelah kolom lain dibuang.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** kasus A setelah diurutkan menurut `Terjadi`:

```text
07.30,Login HP biasa,Berhasil
08.10,Login perangkat baru,Berhasil
08.14,Perubahan email pemulihan,Berhasil
```

**Cara membaca:** kiri menunjukkan waktu, tengah kegiatan dan kanan hasil. `Berhasil` menerangkan bahwa kegiatan terlaksana. Kata itu tidak menyebut siapa yang melakukannya.

**Berhasil jika** baris pertama berubah dari 08.14 menjadi 07.30 dan kamu menandai dua kejadian yang tidak dikenali tanpa menuduh orang tertentu. Pengurutan teks jam cocok untuk contoh ini karena formatnya dua digit, pada hari dan zona waktu yang sama.

**Praktik:** "Saya tidak mengenali login berhasil dari perangkat baru pukul 08.10 dan perubahan email pemulihan pukul 08.14. Mohon bantu amankan akun dan periksa perubahan pengaturan pemulihan."

</details>

**Tantangan mandiri:** dua kejadian baru diketahui Nara pada menit yang sama. Tampilkan kolom `Terjadi`, `Diketahui`, dan `Kegiatan` untuk kasus A. Hitung berapa menit jeda untuk setiap kejadian yang tidak dikenali. Tentukan apakah keduanya terjadi bersamaan.

<details>
<summary>Cek tantangan mandiri</summary>

Pada perintah kasus A, gunakan `cut -d, -f2,3,4` untuk mengambil kolom 2, 3, dan 4 yang dipisahkan koma. Login terjadi 08.10 dan diketahui 08.20, selisih **10 menit**. Perubahan email terjadi 08.14 dan diketahui 08.20, selisih **6 menit**. Waktu diketahui sama, waktu kejadian berbeda.

</details>

</details>

<details name="sesi-18">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: dari mana asal tiap pernyataanmu?

Pilih satu kalimat dari laporanmu. Tunjukkan kata yang berasal dari riwayat, keterangan Nara, atau dugaan teman. Apakah ada bagian yang terdengar lebih pasti daripada buktinya?

**Jawab dulu:** `18.6 | Tadi saya ... | Potongan kalimat: ... | Sumbernya: ... | Saya pertahankan atau revisi karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya ragu menulis 'tidak saya kenali' karena tidak tahu siapa pelakunya. Setelah mengecek, kalimat itu memang sesuai keterangan Nara. Saya pertahankan tanpa menambah nama orang."

</details>

</details>

<details name="sesi-18">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: sisihkan waktu untuk memeriksa laporan

Rencanakan satu kali baca ulang laporan rekaan. Tentukan apa yang diperiksa lebih dulu dan bagaimana kamu menandai kalimat yang belum punya dasar.

**Rencanaku:** `18.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sebelum sesi 19, saya akan mencocokkan dua waktu dan dua kejadian dengan tabel. Jika satu kalimat tidak punya sumber, saya beri tanda tanya lalu perbaiki sebelum menyelesaikan laporan."

</details>

</details>

Rujukan: [R27 - Google, aktivitas keamanan yang tidak dikenali](https://support.google.com/accounts/answer/6294825?hl=id).

[Sebelumnya](./17-dos-dan-ddos.md) | [Daftar sesi](../README.md) | [Lanjut ke 19: Cadangan dan pemulihan](./19-cadangan-dan-pemulihan.md)
