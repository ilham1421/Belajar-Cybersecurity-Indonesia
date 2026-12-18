# 08. Izin aplikasi dan situs

**Lab hari ini:** pilih izin yang cukup untuk satu foto. Bandingkan izin aplikasi rekaan dengan pilihan izin situs di Firefox. Firefox adalah peramban (*browser*), yaitu aplikasi untuk membuka halaman web.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), `grep`, [tabel izin](../bahan-lab/izin.csv) dan menu Firefox di Kali. Tidak perlu HP, kamera, mikrofon atau foto asli.

<details open name="sesi-08">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: meminjam kamera

Teman meminjam kamera untuk memotret tugas hari ini. Kamu bisa meminjamkan kamera tanpa menyerahkan buku alamat atau membiarkannya membawa kamera selamanya.

## 2. Inti izin aplikasi

- **Izin aplikasi** membatasi fitur atau data yang boleh dipakai. Di browser, izin juga bisa diatur per situs.
- Kamera menangkap gambar, mikrofon menangkap suara, dan lokasi menunjukkan posisi.
- Sebagian izin bisa dibatasi untuk satu kali, selama aplikasi digunakan, atau sepanjang waktu.
- Menolak izin dapat membatasi satu fitur tanpa menghentikan seluruh aplikasi.

**Pindai cepat:** temukan izin yang berkaitan dengan posisi HP.

## 3. Temukan pola: satu aplikasi, dua keputusan

Pada pagi hari Nara membaca bahan kelas dan menolak akses mikrofon. Ia tetap bisa membaca. Siangnya, di aplikasi yang sama, ia ingin menyampaikan pendapat dalam diskusi suara. Temannya tidak mendengar apa pun sampai Nara mengizinkan mikrofon.

Mengapa dua pilihan berbeda itu sama-sama masuk akal? Simpulkan aturan untuk memilih izin dan lamanya.

**Jawab dulu:** `08.3 | Yang berubah: ... | Saya beri izin jika ... dan selama ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** izin lokasi.

Yang berubah adalah kegiatan Nara. Membaca tidak memakai mikrofon. Berbicara perlu mikrofon untuk mengirim suara ke kelas. Berikan izin yang dibutuhkan oleh fitur yang sedang dipakai, selama dibutuhkan.

<details>
<summary>Pendalaman opsional: cara memilih batas waktu izin</summary>

Saat muncul pertanyaan "Izinkan aplikasi mengakses kamera?", HP sedang meminta keputusan darimu. Izin kamera memungkinkan aplikasi memakai kamera sesuai batas yang diberikan. Menolak izin mungkin membuat fungsi memotret tidak bekerja, tetapi kamu masih bisa memakai fungsi lain yang tidak bergantung pada kamera.

### Menentukan izin yang cukup

1. **Sebutkan kegiatan saat ini.** Membaca materi dan berbicara di kelas daring adalah dua kegiatan berbeda, walau aplikasinya sama.
2. **Hubungkan kegiatan dengan izin.** Kamera menangkap gambar, mikrofon menangkap suara, lokasi menunjukkan posisi, sedangkan kontak berisi informasi orang lain.
3. **Pilih batas waktunya.** Jika cukup dipakai saat fitur dibuka, batasi sampai di situ. Izin sepanjang waktu dapat memberi akses juga saat aplikasi tidak sedang digunakan. Pilihan yang muncul bergantung pada jenis izin dan versi HP.

Jika kebutuhan izinnya belum jelas, kamu boleh menunda dan membaca penjelasan fitur. Permintaan izin yang terasa aneh belum cukup untuk menuduh aplikasi itu berbahaya.

### Contoh dikerjakan

Nara membuka aplikasi perekam suara untuk merekam latihan membaca. Aplikasi meminta mikrofon.

- Yang ingin dibuat adalah rekaman suara. Tanpa mikrofon, suara tidak masuk.
- Nara hanya merekam saat membuka aplikasi itu. Ia tidak membutuhkan akses terus-menerus.

> Contoh jawaban: Saya izinkan mikrofon saat aplikasi digunakan karena Nara sedang merekam suara. Kalau hanya memutar rekaman lama, Nara tidak perlu merekam suara baru.

</details>

</details>

</details>

<details name="sesi-08">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: pilih izin dan durasinya

**Tanpa melihat catatan**, tentukan izin berdasarkan fungsi yang dipakai dan lama kebutuhannya. Anggap HP Nara menyediakan pilihan tolak, izinkan sekali, saat digunakan, atau sepanjang waktu untuk lokasi.

| Kegiatan Nara | Izin yang diminta |
| --- | --- |
| 1. Menghitung nilai dengan kalkulator biasa | Membaca kontak |
| 2. Memotret tugas lewat aplikasi pemindai | Kamera |
| 3. Mengikuti petunjuk jalan saat peta terbuka | Lokasi sepanjang waktu |

**Jawab dulu:**

```text
08.4
1. Kontak: ... karena ...
2. Kamera: ... karena ...
3. Lokasi: ... karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **Tolak kontak.** Menjumlahkan angka tidak membutuhkan nomor telepon teman.
2. **Izinkan kamera saat digunakan.** Aplikasi pemindai memakai kamera untuk mengambil gambar tugas.
3. **Izinkan lokasi saat digunakan.** Posisi diperlukan untuk menunjukkan arah selama peta terbuka. Cerita tidak menunjukkan kebutuhan melacak lokasi setelahnya.

Izin kamera sekali juga tepat jika Nara hanya memindai satu tugas dan HP menyediakan pilihan itu.

</details>

</details>

<details name="sesi-08">
<summary>Tahap 5 | Lab praktik: bandingkan dua izin</summary>

## 5. Lab praktik: izin untuk satu foto tugas

**Analisis:** Nara ingin mengirim satu foto tugas yang sudah ada di galeri. Ada juga foto keluarga. Duga apakah menolak izin kamera akan menghalangi Nara memilih foto lama. Bandingkan dengan kebutuhan mengambil foto baru.

**Praktik di Kali:** dari terminal di `bahan-lab`, ambil hanya baris aplikasi `Kelas` dengan `grep`. Tulis `Kegiatan | Izin | Keputusan` untuk diskusi suara, mengambil foto baru dan melampirkan foto lama.

<details>
<summary>Pertama kali membuka pengaturan Firefox</summary>

1. Di menu aplikasi Kali, cari **Firefox** atau **Firefox ESR**. Kita memakai halaman pengaturan bawaan untuk melihat di mana izin situs dikelola.
2. Buka tombol tiga garis di kanan atas, lalu **Settings** (Pengaturan). Kotak alamat di atas jendela untuk membuka situs. Gunakan kotak pencarian **di dalam halaman pengaturan**.
3. Di **Privacy & Security > Permissions** (Privasi dan Keamanan > Izin), cari baris **Camera** dan **Microphone**. Tombol di samping masing-masing baris membuka daftar pengaturan situs untuk alat itu. Cukup temukan tombolnya. Tidak perlu mengizinkan akses atau menyimpan perubahan.

</details>

Di **pengaturan Firefox**, cari letak izin kamera dan mikrofon. Cukup temukan kedua pengaturan, tanpa membuka situs, memberikan izin atau mengubah pilihan. Jika Firefox belum tersedia, kerjakan bagian tabel dan catat bahwa perbandingan browser belum dilakukan.

<details>
<summary>Petunjuk | Pilih baris dan temukan izin di Firefox</summary>

```bash
head -n 1 izin.csv
grep '^Kelas,' izin.csv
```

**Arti tiap baris:**

1. `head` membaca dari atas. `-n 1` meminta satu baris pertama `izin.csv`. Gunakan judul kolom untuk membedakan fitur, izin, dan keputusan.
2. `grep` menampilkan baris yang cocok. Pada `'^Kelas,'`, `^` berarti awal baris dan koma mengakhiri nama aplikasi. Hasilnya hanya baris dengan `Kelas` di kolom pertama. Izin aplikasi tidak berubah.

Nama menu bisa berbeda antarversi. Jangan kirim nama situs atau tangkapan layar.

</details>

**Kreasi:** jika HP menawarkan pemilihan foto tertentu, rancang cara mengirim satu foto saja. Pilih alternatif kalau aplikasi tidak mendukungnya.

**Bukti praktik:** `08.5 | Diskusi/foto baru/foto lama: ... | Panel Firefox ditemukan/belum: ... | Untuk foto lama: ... | Jika tidak tersedia: ...`

Sebelum mengecek, tandai penjelasanmu tentang risiko akses galeri: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika menu berbeda, ketik `camera` atau `kamera` di pencarian pengaturan, lalu cari `microphone` atau `mikrofon`. Daftar situs yang kosong bukan bukti kamera rusak. Jika bagian tabel kosong, periksa huruf K besar dan koma pada pola `'^Kelas,'`.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** pencarian aplikasi Kelas:

```text
Kelas,Diskusi suara,Mikrofon,Saat digunakan
Kelas,Ambil gambar,Kamera,Ditolak
Kelas,Lampiran,Foto,Hanya foto yang dipilih
```

**Cara membaca:** kolom kedua menunjukkan kegiatan, ketiga menunjukkan apa yang diakses, dan keempat menunjukkan batasnya. Penolakan kamera untuk mengambil gambar tidak menghalangi pemilihan foto lama pada contoh ini.

**Berhasil jika** kamu bisa menjelaskan ketiga keputusan. Di Firefox, cukup tunjukkan letak pengaturan izin **situs** atau catat jika belum menemukannya. Isinya tidak harus sama dengan izin aplikasi HP. Keduanya tidak membuktikan foto sudah diunggah.

Untuk Nara, pilih satu foto, periksa latar dan tujuan pengiriman. Bila tidak ada pilihan terbatas, tanyakan jalur resmi lain kepada guru.

</details>

**Tantangan mandiri:** Nara ingin melihat petunjuk arah, lalu menutup aplikasi. Ganti nama aplikasi yang dicari di tabel menjadi `Peta`. Catat izin dan batas waktunya. Tentukan apakah ada bukti bahwa aplikasi mendapat izin sepanjang waktu.

<details>
<summary>Cek tantangan mandiri</summary>

`grep '^Peta,' izin.csv` memilih baris yang diawali `Peta,`. Hasilnya `Peta,Petunjuk arah,Lokasi,Saat digunakan`. Tabel menunjukkan izin lokasi selama penggunaan. Ia tidak mencatat izin sepanjang waktu atau riwayat lokasi yang benar-benar dibaca.

</details>

</details>

<details name="sesi-08">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apa arti kata "bisa"?

Baca ulang kalimatmu tentang foto keluarga. Apakah kamu menulis sesuatu yang mungkin terjadi atau yang sudah terjadi? Bandingkan pilihan katamu dengan informasi di soal.

**Jawab dulu:** `08.6 | Tadi saya ... | Kata yang saya pilih: ... | Saya pertahankan atau ganti karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin semua foto sudah terkirim. Saya mencampuradukkan izin membaca dengan tindakan mengunggah. Saya ubah menjadi 'aplikasi bisa mengakses foto lain'."

</details>

</details>

<details name="sesi-08">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: ubah kebiasaan langsung menekan tombol

Pilih waktu untuk mencoba satu contoh izin rekaan. Buat pengingat pendek yang membantumu berhenti dan menyebutkan kebutuhan aplikasi sebelum memilih izin.

**Rencanaku:** `08.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Setelah sesi ini, saya akan berlatih dengan contoh aplikasi kelas. Jika ingin langsung menekan Izinkan, saya baca pengingat 'Sedang melakukan apa?' lalu sebut satu izin yang cocok."

</details>

</details>

Rujukan: [R45 - Mozilla, izin kamera dan mikrofon di Firefox](https://support.mozilla.org/kb/how-manage-your-camera-and-microphone-permissions) | [R15 - Android, izin aplikasi](https://support.google.com/android/answer/9431959?hl=id).

[Sebelumnya](./07-malware-dan-pembaruan.md) | [Daftar sesi](../README.md) | [Lanjut ke 09: IP, DNS, dan router](./09-ip-dns-dan-router.md)
