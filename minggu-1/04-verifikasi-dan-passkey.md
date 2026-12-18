# 04. Verifikasi dan passkey

**Lab hari ini:** cari bukti apakah Nara sudah bisa menyerahkan HP lama tanpa kehilangan akses sekolah.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal di `bahan-lab` dan [catatan verifikasi rekaan](../bahan-lab/verifikasi.csv). Tidak perlu HP, akun, atau kode asli.

<details open name="sesi-04">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: mengambil paket

Saat mengambil paket, menyebut nama saja kadang belum cukup. Petugas juga meminta bukti bahwa kamu penerimanya.

## 2. Inti verifikasi

- **Verifikasi** berarti memeriksa bukti. Saat masuk ke akun, **faktor** adalah jenis bukti: sesuatu yang kamu tahu, pegang, atau ciri dirimu.
- **2FA** (*two-factor authentication*) memakai dua faktor. **MFA** (*multi-factor authentication*) memakai dua faktor atau lebih.
- **OTP** (*one-time password*) adalah kode sekali pakai. Jangan membacakannya kepada orang lain atau menyetujui permintaan masuk yang tidak kamu mulai.
- **Passkey** adalah kunci digital untuk masuk ke layanan tertentu. Kamu bisa menggunakannya dengan membuka kunci perangkat lewat PIN (kode pribadi) atau sidik jari.

**Pindai cepat:** cari singkatan untuk kode yang hanya bisa dipakai sekali.

## 3. Temukan pola: sama-sama dua langkah

Layanan A meminta kata sandi lalu jawaban atas pertanyaan rahasia. Layanan B meminta kata sandi lalu persetujuan dari HP yang sudah terdaftar. Keduanya meminta dua langkah.

Mana yang menggunakan dua **jenis** bukti? Simpulkan cara membedakan jumlah langkah dari jumlah faktor.

**Jawab dulu:** `04.3 | A memakai bukti ... | B memakai bukti ... | Aturan saya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** OTP.

Hitung **jenis buktinya**, bukan berapa kali kamu diminta menjawab. A memakai dua hal yang diketahui. B menggabungkan pengetahuan tentang sandi dengan kepemilikan HP terdaftar. Jadi B menggunakan dua faktor.

<details>
<summary>Pendalaman opsional: faktor, passkey, dan pergantian HP</summary>

| Jenis bukti | Contoh |
| --- | --- |
| Sesuatu yang kamu tahu | Kata sandi atau PIN. |
| Sesuatu yang kamu pegang | HP terdaftar yang menerima permintaan persetujuan. |
| Ciri dirimu | Sidik jari yang diperiksa perangkat. |

### Dua cara masuk yang mungkin kamu temui

- **Sandi dan aplikasi verifikasi.** Setelah sandi, layanan meminta bukti dari perangkat terdaftar. Bentuknya bisa berupa persetujuan atau kode sekali pakai (*OTP*). Hanya setujui permintaan yang kamu mulai sendiri dan detailnya sesuai. Jangan membacakan kode kepada siapa pun.
- **Passkey atau kunci sandi.** Perangkat menyiapkan kunci untuk layanan tertentu. Saat masuk, kamu membuka kunci perangkat dengan PIN atau sidik jari. Perangkat membuktikan kepemilikan kunci tanpa mengirim PIN atau sidik jari ke situs. Situs tiruan dengan alamat berbeda tidak bisa memakai passkey untuk layanan asli.

Jika HP hilang atau diganti, Nara tetap perlu cara masuk. Karena itu, ia perlu tahu cara pemulihan resmi, misalnya lewat alamat email pemulihan yang masih bisa dibuka.

### Contoh dikerjakan

Nara mulai login sendiri di laptop. HP meminta persetujuan, tetapi nama layanan yang tampil berbeda.

1. Nara memang baru memulai login. Petunjuk ini cocok.
2. Nama layanannya berbeda. Petunjuk kedua tidak cocok, jadi Nara belum bisa memastikan permintaan itu miliknya.

> Contoh jawaban: Saya menolak persetujuan karena nama layanannya berbeda. Saya akan memeriksa kembali lewat aplikasi resmi.

</details>

</details>

</details>

<details name="sesi-04">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: dua layanan dan satu notifikasi

**Tanpa melihat catatan**, pilih cara masuk untuk kedua layanan. Lalu tentukan respons Nara saat ada permintaan masuk yang tidak ia buat.

1. Di HP pribadi, email mendukung passkey. Nara ingin mengurangi risiko tertipu halaman login palsu.
2. Portal kelas hanya menyediakan sandi dan aplikasi verifikasi.
3. Saat sedang makan dan tidak mencoba masuk, Nara mendapat permintaan persetujuan login.

**Jawab dulu** tanpa menuliskan sandi atau kode:

```text
04.4
1. Pilih ... karena ...
2. Gunakan ... bersama ... karena ...
3. Saya akan ... karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. Pilih **passkey** di perangkat pribadi karena kuncinya terikat pada layanan yang sesuai. Ini membantu melindungi Nara saat ada halaman login tiruan.
2. Gunakan **sandi unik dan aplikasi verifikasi**. Sandi saja belum memenuhi kedua bukti yang diminta layanan.
3. **Tolak** karena Nara tidak memulai login. Buka aplikasi resmi sendiri untuk memeriksa apakah ada aktivitas lain yang tidak dikenali.

</details>

</details>

<details name="sesi-04">
<summary>Tahap 5 | Lab praktik: periksa bukti sebelum berganti HP</summary>

## 5. Lab praktik: pilihan masuk di perangkat

**Analisis:** Nara punya HP baru. Aplikasi verifikasi sekolah masih di HP lama. Apakah melihat nama suatu metode di pengaturan sudah membuktikan bahwa akun sekolah bisa dipakai di HP baru?

**Praktik di Kali:** lihat nama kolom, lalu ambil baris sekolah saja. Terakhir lihat semua catatan perangkat baru. Jangan menggabungkan bukti dari layanan berbeda.

Di tabel **CSV** ini, setiap baris setelah judul adalah satu catatan. Koma memisahkan isi kolom. Misalnya, `Layanan,Perangkat` berarti baca nama layanan di kiri koma dan perangkat di kanannya.

```bash
head -n 1 verifikasi.csv
grep '^Sekolah,' verifikasi.csv
grep ',Baru,' verifikasi.csv
```

**Arti tiap baris:**

1. `head` membaca dari atas. `-n 1` membatasi tampilan ke satu baris pertama `verifikasi.csv`, yaitu judul kolom.
2. `grep` menampilkan baris yang cocok. Dalam `'^Sekolah,'`, `^` berarti awal baris dan koma menandai akhir kolom pertama. Dengan begitu, `SekolahLain` tidak ikut terpilih.
3. `grep ',Baru,'` mencari nilai `Baru` di antara dua koma. Kali ini yang dipilih adalah perangkat baru dari semua layanan. Lihat lagi kolom `Layanan` sebelum menyimpulkan.

`Teruji` di tabel ini berarti Nara sudah berhasil memakai metode itu pada layanan dan perangkat yang tercatat.

Temukan satu baris yang membuktikan keberhasilan di HP baru. Bandingkan nama layanannya dengan layanan yang ingin dipertahankan.

**Kreasi:** buat aturan singkat kapan Nara boleh menyerahkan HP lama dan cara menunda jika ada penelepon meminta OTP.

**Bukti praktik:** `04.5 | Teruji di HP baru untuk: ... | Status dua metode sekolah di HP baru: ... | Yang belum terbukti: ... | Aturan untuk Nara: ...`

Sebelum mengecek, tandai keputusanmu tentang kapan HP lama boleh diserahkan: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika hasil pencarian sekolah masih memuat HP lama, itu wajar. Baris kedua perintah menyaring layanan saja. Pencarian `',Baru,'` membaca ulang seluruh berkas, bukan menyaring hasil sebelumnya. Cocokkan dua kolom pertama pada tiap baris.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** pencarian perangkat baru:

```text
Sekolah,Baru,Aplikasi verifikasi,Belum diuji
Sekolah,Baru,Passkey,Ditawarkan
Email,Baru,Passkey,Teruji
```

**Cara membaca:** dari kiri ke kanan, baca layanan, perangkat, cara masuk, lalu status. `Ditawarkan` berarti pilihannya ada. `Belum diuji` berarti belum ada hasil percobaan. Hanya `Teruji` yang mencatat keberhasilan.

**Berhasil jika** kamu menemukan bukti untuk email di HP baru dan bisa menjelaskan mengapa bukti itu belum cukup untuk menyerahkan HP lama.

**Praktik:** "Saya tidak memberikan kode melalui telepon. Saya akan menghubungi sekolah sendiri." Akhiri panggilan. Ikuti prosedur resmi dan pastikan Nara sendiri bisa masuk serta menyelesaikan verifikasi di perangkat baru sebelum melepaskan yang lama.

</details>

**Tantangan mandiri:** baterai HP baru habis. Tampilkan hanya catatan HP lama. Untuk layanan mana ada bukti pernah berhasil masuk? Untuk layanan mana tabel ini belum memberi jawaban?

<details>
<summary>Cek tantangan mandiri</summary>

`grep ',Lama,' verifikasi.csv` memilih baris yang memuat nilai `Lama` di antara dua koma. Hasilnya `Sekolah,Lama,Aplikasi verifikasi,Teruji`. Tidak ada catatan email di HP lama. Itu belum membuktikan bahwa email gagal dibuka.

</details>

</details>

<details name="sesi-04">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apa yang kamu anggap sudah beres?

Apa bukti yang kamu pakai untuk menyatakan HP baru siap? Periksa apakah bukti itu sudah ada di cerita atau baru kamu bayangkan. Sesuaikan keputusanmu jika perlu.

**Jawab dulu:** `04.6 | Tadi saya ... | Bukti atau dugaan saya: ... | Sebelum memutuskan, saya perlu ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya ragu karena HP baru memang tersedia, tetapi Nara belum pernah masuk dari sana. Keraguan itu beralasan. Saya tetap menunggu bukti bahwa verifikasinya berhasil."

</details>

</details>

<details name="sesi-04">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: siapkan pengingat saat terburu-buru

Pilih waktu untuk menulis dua pengingat bagi Nara sebelum berganti HP. Rencanakan apa yang ia lakukan jika tenggat penyerahan datang lebih dulu. Gunakan cerita saja.

**Rencanaku:** `04.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Nanti sore saya akan menulis dua cek: akses dari HP baru dan bantuan resmi bila gagal. Kalau hanya sempat menulis satu kalimat, saya tulis kapan Nara perlu menunda penyerahan."

</details>

</details>

Rujukan: [R11 - Bantuan Akun Google, verifikasi dan kunci sandi](https://support.google.com/accounts/answer/10956730?hl=id) | [R34 - NIST, pengelolaan metode autentikasi](https://csrc.nist.gov/pubs/sp/800/63/b/4/final).

[Sebelumnya](./03-sandi-unik.md) | [Daftar sesi](../README.md) | [Lanjut ke 05: Login dan izin](./05-login-dan-izin.md)
