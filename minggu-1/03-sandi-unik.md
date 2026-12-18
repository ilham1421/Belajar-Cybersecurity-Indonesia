# 03. Satu sandi untuk semua akun?

**Lab hari ini:** gunakan huruf sebagai penanda (label) untuk tiga sandi rekaan. Hitung berapa akun yang memakai label sama, lalu ganti satu label.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan terminal. Bahannya hanya huruf rekaan. Jangan mengetik sandi atau identitas asli.

<details open name="sesi-03">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: gantungan kunci

Nara membawa kunci loker, rumah, dan toko. Beberapa pintu bisa memakai kunci yang sama. Saat kunci loker hilang, Nara harus memutuskan pintu mana saja yang perlu diperhatikan.

## 2. Inti keamanan akun

- **Akun** adalah identitasmu di satu layanan. **Sandi** adalah rahasia untuk membuktikan kepemilikan akun.
- Sandi **bocor** jika diketahui pihak yang tidak berhak. Sandi panjang yang sulit ditebak membantu selama masih rahasia.
- **Email pemulihan** membantu kamu mendapatkan kembali akses ke akun lain.
- **Pengelola sandi** membantu membuat dan menyimpan sandi agar kamu tidak perlu menghafal semuanya.

**Pindai cepat:** temukan alat yang membantu menyimpan banyak sandi berbeda.

## 3. Temukan pola: satu perubahan dalam dua rencana

Huruf berikut hanya label rekaan. Huruf sama berarti sandi sama. Baca setiap kolom dari atas ke bawah.

| Akun | Rencana 1 | Rencana 2 |
| --- | --- | --- |
| Forum | A | B |
| Email utama | A | C |
| Toko daring | A | D |

Sandi forum bocor. Pada tiap rencana, tentukan akun **lain** yang memakai rahasia yang ikut bocor. Apa aturan yang bisa kamu simpulkan untuk membatasi dampak kebocoran?

**Jawab dulu:** `03.3 | Rencana 1: ... | Rencana 2: ... | Aturan saya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** pengelola sandi.

Pada rencana 1, email dan toko sama-sama memakai A. Pada rencana 2, hanya forum yang memakai B. Jadi, gunakan sandi berbeda untuk setiap akun. Akun yang memakai sandi sama ikut berisiko, tetapi belum tentu sudah dimasuki orang lain.

Ingat fungsi email pemulihan saat memilih akun yang didahulukan.

<details>
<summary>Pendalaman opsional: panjang sandi, keunikan, dan urutan prioritas</summary>

| Keputusan | Manfaat |
| --- | --- |
| Pakai sandi panjang yang sulit ditebak. | Orang lain lebih sulit menebaknya dari informasi umum tentangmu. |
| Pakai sandi unik untuk setiap akun. | Kalau sandi satu layanan bocor, sandi akun lain tetap berbeda. |

Mengganti sandi di forum hanya mengubah catatan akun forum. Kalau sebelumnya kamu memakai sandi yang sama di toko daring, sandi lama masih berlaku di toko itu sampai kamu menggantinya di sana juga.

Untuk menentukan akun mana yang perlu didahulukan, lihat akun yang menjadi jalan pemulihan akun lain. Misalnya, saat lupa sandi toko, Nara bisa mendapat petunjuk pemulihan melalui email utamanya.

### Contoh dikerjakan

Gunakan label rekaan: loker memakai kunci **X**, rumah memakai **X**, toko memakai **Y**. Kunci loker hilang.

1. Cari label milik loker, yaitu X.
2. Cari pintu **lain** dengan label X. Hanya rumah yang sama. Kunci toko berbeda.
3. Bedakan risiko dan bukti. Rumah ikut berisiko, tetapi belum tentu ada orang yang sudah masuk.

> Contoh jawaban: Rumah ikut berisiko karena kuncinya sama dengan loker. Saya perlu mengganti kedua kunci dan membedakannya.

</details>

</details>

</details>

<details name="sesi-03">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: tentukan prioritas

**Tanpa melihat catatan**, gabungkan dampak pemakaian ulang dengan fungsi email pemulihan. Nara memakai label P untuk toko dan email pemulihan, tetapi Q untuk forum. Toko memberi tahu bahwa sandinya bocor. Tentukan urutan dua akun yang perlu diamankan dan alasan forum berbeda.

**Jawab dulu:** `03.4 | Dahulukan ... karena ... | Lalu ... | Forum berbeda karena ...`

<details>
<summary>Cek jawaban tahap 4</summary>

Dahulukan email karena memakai P dan membantu pemulihan akun lain. Segera amankan juga toko, sumber pemberitahuan kebocoran. Ganti sandi keduanya lewat layanan resmi dengan sandi baru yang berbeda. Forum memakai Q sehingga sandi forum tidak ikut terungkap dari kejadian ini. Email pemulihannya tetap perlu dijaga.

</details>

</details>

<details name="sesi-03">
<summary>Tahap 5 | Lab praktik: hitung label yang berulang</summary>

## 5. Lab praktik: tiga akun, berapa kelompok?

**Analisis:** tiga posisi berikut mewakili email pemulihan, toko, dan forum. Huruf yang sama berarti sandinya sama. Prediksi apa yang terjadi jika hanya akun pertama berganti label.

**Praktik di Kali:** gunakan huruf rekaan saja. Sebelum menjalankan baris kedua dan ketiga, prediksi angka terbesar yang akan muncul.

```bash
printf '%s\n' A A A
printf '%s\n' A A A | sort | uniq -c
printf '%s\n' B A A | sort | uniq -c
```

**Arti tiap baris:**

1. `printf` menampilkan teks sesuai pola. Dalam `'%s\n'`, `%s` diisi satu huruf dan `\n` berarti pindah baris. Pola diulang untuk setiap `A`.
2. `printf` membuat daftar yang sama. Setiap `|` meneruskan hasil ke perintah di kanannya. `sort` mengurutkan huruf agar yang sama bersebelahan. `uniq -c` menyatukan baris sama yang berurutan dan menampilkan jumlahnya (`-c`).
3. `printf` sekarang menerima `B A A`. Hanya label pertama yang berubah. `sort` dan `uniq -c` menghitung ulang kelompoknya. Tidak ada sandi akun yang diubah.

Contoh hasil: `2 P` berarti dua akun memakai label P. Catat angka terbesar pada dua hasil hitung.

**Kreasi:** tekan panah atas untuk memanggil kembali baris terakhir. Ganti kedua `A` dengan dua huruf berbeda yang belum dipakai. Jalankan lagi. Tentukan akun yang akan didahulukan dan alasannya.

**Bukti praktik:** `03.5 | Angka terbesar: ... lalu ... lalu ... | Akun pertama: ... karena ...`

Sebelum mengecek, tandai alasanmu memilih akun pertama: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika yang terlihat hanya deretan huruf, periksa apakah baris hitung lengkap sampai `uniq -c`. Jika semua huruf tercetak di satu baris, periksa `\n` dalam pola `printf`. Itu garis miring terbalik diikuti huruf `n`. Tetap gunakan label rekaan.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** untuk susunan `B A A` setelah diurutkan dan dihitung:

```text
      2 A
      1 B
```

**Cara membaca:** angka di kiri adalah jumlah pemakai label di kanan. Dua akun memakai A dan satu memakai B. Totalnya masih tiga akun. Dari hasil yang sudah diurutkan saja, kamu tidak tahu posisi akun masing-masing.

**Berhasil jika** angka terbesar turun dari `3` ke `2`, lalu `1`. Jika masih `2`, lihat label mana yang berulang. Urutan baris hasil tidak penting.

Email pemulihan didahulukan karena membantu mendapatkan kembali akses ke layanan lain. Dalam penggunaan nyata, pemilik bisa memakai pengelola sandi tepercaya agar tidak perlu menghafal semuanya. Huruf di lab hanya penanda, bukan contoh sandi.

</details>

**Tantangan mandiri:** ada empat akun berurutan `C A C B`. Sebelum menghitung, catat dua posisi yang memakai label sama. Ganti daftar huruf di perintah hitung dengan empat huruf itu. Periksa apakah dua huruf yang awalnya berjauhan ikut terhitung bersama.

<details>
<summary>Cek tantangan mandiri</summary>

Hasilnya `1 A`, `1 B`, dan `2 C`. `sort` mendekatkan kedua C sebelum `uniq -c` menghitungnya. Posisi 1 dan 3 diketahui dari daftar awal. Tanpa `sort`, dua C yang terpisah akan dihitung dalam kelompok berbeda.

</details>

</details>

<details name="sesi-03">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: mengapa akun itu dulu?

Lihat urutan yang kamu pilih. Apakah alasanmu terkait seberapa sering akun dipakai, kemudahan mengingat sandi, atau fungsi akun bagi layanan lain? Periksa apakah keyakinanmu tadi ditopang alasan yang sesuai.

**Jawab dulu:** `03.6 | Tadi saya ... | Dasar pilihan saya: ... | Urutan saya tetap/berubah karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin memilih toko dulu karena sering dipakai. Saya lupa bahwa email membantu memulihkan akun lain. Sekarang saya akan memeriksa fungsi tiap akun sebelum menentukan urutan."

</details>

</details>

<details name="sesi-03">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: pecah pekerjaan menjadi langkah kecil

Rencanakan latihan mengurutkan tiga akun rekaan. Tentukan langkah pertama dan cara melanjutkan jika terhenti. Tulis jenis akun saja, tanpa alamat email atau sandi.

**Rencanaku:** `03.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Setelah sarapan, saya akan mengurutkan email, toko, dan forum di kertas serta memberi alasan. Kalau terputus, saya tandai akun berikutnya supaya bisa lanjut tanpa mengulang."

</details>

</details>

Rujukan: [R07 - SANS OUCH!, kisah penggunaan ulang sandi](https://www.sans.org/newsletters/ouch/three-simple-steps-to-online-security) | [R34 - NIST, pedoman autentikasi](https://csrc.nist.gov/pubs/sp/800/63/b/4/final).

[Sebelumnya](./02-phishing.md) | [Daftar sesi](../README.md) | [Lanjut ke 04: Verifikasi dan passkey](./04-verifikasi-dan-passkey.md)
