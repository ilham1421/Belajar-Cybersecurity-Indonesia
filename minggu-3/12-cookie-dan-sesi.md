# 12. Kenapa situs masih ingat kamu?

**Lab hari ini:** tirukan status masuk dua layanan dan satu pilihan bahasa dengan tiga tulisan sementara di terminal. Amati bagian yang berubah setiap kali pengguna keluar.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan tiga label rekaan: `Portal`, `Email`, `Bahasa`. Pilih alat lokal. Jangan membuka akun atau membaca cookie asli.

<details open name="sesi-12">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: kartu anggota perpustakaan

Di perpustakaan, Nara menunjukkan kartu anggota saat masuk. Setelah itu, ia bisa berpindah rak tanpa menunjukkan kartu lagi. Di portal sekolah, Nara juga bisa berpindah halaman setelah sekali masuk.

## 2. Inti cookie dan sesi

- **Sesi login** adalah masa ketika layanan masih mengenali pengguna yang sudah masuk.
- **Cookie** adalah catatan kecil yang bisa disimpan browser untuk suatu situs.
- **Tab** adalah tempat membuka satu halaman di jendela browser. **Kunci layar** membatasi penggunaan perangkat. **Keluar** adalah tindakan pada akun di layanan.

**Pindai cepat:** apa nama catatan kecil yang disimpan browser untuk suatu situs?

## 3. Temukan pola: apa yang masih diingat?

Nara memilih bahasa Indonesia di portal, lalu masuk dan membuka halaman tugas pribadi. Setelah memilih Keluar, halaman tugas memintanya masuk lagi. Halaman depan tetap memakai bahasa Indonesia.

Dari dua perubahan itu, simpulkan apakah semua hal yang diingat situs harus hilang bersamaan. Bukti mana yang lebih relevan untuk menilai status login?

**Jawab dulu:** `12.3 | Yang masih diingat: ... | Yang diminta lagi: ... | Kesimpulan: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** cookie.

Pilihan bahasa dapat tersimpan terpisah dari sesi login. Permintaan masuk lagi pada halaman pribadi lebih relevan untuk menilai akses saat ini daripada bahasa halaman depan. Dari tampilan bahasa saja, kita tidak tahu cara situs menyimpannya.

Menutup tab menghilangkan halaman dari layar. Mengunci layar membatasi pemakaian perangkat. Untuk mengakhiri akses, pilih Keluar pada setiap layanan yang dipakai.

<details>
<summary>Pendalaman opsional: mengapa pilihan bahasa masih tersimpan?</summary>

Setiap halaman bisa memerlukan permintaan baru. HTTP sendiri tidak otomatis mengingat siapa yang membuat permintaan sebelumnya. Karena itu, layanan perlu cara untuk mengingat bahwa Nara sudah masuk.

- **Sesi login** adalah masa ketika layanan masih mengakui bahwa Nara sudah masuk. Sesi bisa berakhir ketika Nara keluar atau ketika batas waktunya habis.
- **Cookie** adalah catatan kecil yang bisa disimpan browser untuk suatu situs. Dalam salah satu cara kerja yang umum, situs memakai cookie seperti tanda pengenal untuk menghubungkan permintaan berikutnya dengan sesi yang masih berlaku. Cookie lain bisa sekadar menyimpan pilihan bahasa.

### Apa yang sebenarnya ditutup?

| Tindakan | Yang berubah | Yang belum tentu berubah |
| --- | --- | --- |
| Menutup tab | Satu halaman hilang dari layar. | Status login di layanan. |
| Mengunci layar | Orang lain perlu membuka kunci sebelum memakai layar itu. | Aplikasi yang terbuka dan sesi login. |
| Memilih Keluar atau *Sign out* | Nara meminta layanan mengakhiri sesi login tersebut. | Pilihan tampilan dan status masuk di layanan lain. |

Pada komputer bersama, orang berikutnya mungkin bisa melihat data pribadi jika akun masih terbuka. Bedakan kebutuhan **berhenti sebentar** dari **selesai memakai komputer**.

### Contoh dikerjakan

Nara harus mengambil buku dan akan kembali ke laptop pribadinya. Tugasnya belum selesai.

1. Tujuannya menjaga tampilan selama Nara pergi sebentar.
2. Mengunci layar membatasi siapa yang bisa memakai laptop dan membiarkan pekerjaan tetap terbuka.

> Contoh jawaban: Saya mengunci layar karena hanya pergi sebentar. Tindakan ini menjaga layar selama saya pergi, tetapi tidak mengakhiri login di portal.

</details>

</details>

</details>

<details name="sesi-12">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: layar dan dua layanan

Nara membuka email dan portal sekolah di komputer perpustakaan. Keduanya punya sesi terpisah. Pengguna berikutnya akan memakai komputer yang sama.

**Tanpa melihat catatan**, bedakan efek pada tampilan, perangkat, dan sesi. Untuk tiap tindakan, sebutkan apa yang berubah dan apakah tindakan itu sendiri cukup untuk mengakhiri akses ke kedua layanan. Gunakan cerita saja.

| Tindakan | Pertanyaan penuntun |
| --- | --- |
| A. Menutup tab portal | Apakah hilangnya tampilan sama dengan keluar? |
| B. Mengunci layar | Apakah layanan menerima permintaan keluar? |
| C. Memilih Keluar hanya di portal | Bagaimana dengan email yang juga dibuka? |

**Jawab dulu:**

```text
12.4
A. Yang berubah: ... | Cukup/belum, karena ...
B. Yang berubah: ... | Cukup/belum, karena ...
C. Yang berubah: ... | Cukup/belum, karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

- **A.** Tab portal hilang. Belum cukup karena menutup tab tidak selalu mengakhiri sesi dan email juga belum ditutup.
- **B.** Layar terkunci. Belum cukup karena Nara belum meminta kedua layanan mengakhiri login.
- **C.** Portal menerima permintaan keluar. Belum cukup untuk kedua layanan karena Nara tidak boleh menganggap email otomatis ikut keluar.

</details>

</details>

<details name="sesi-12">
<summary>Tahap 5 | Lab praktik: ubah status dua layanan rekaan</summary>

## 5. Lab praktik: giliran komputer hampir habis

**Analisis:** Nara selesai memakai portal dan email di komputer perpustakaan. Anggap kedua layanan berdiri sendiri. Prediksi apa yang masih terbuka setelah ia keluar dari portal.

**Praktik di Kali:** buat tiga penanda sementara. Mulai dengan kedua layanan berstatus `Masuk` dan bahasa `Indonesia`. Tampilkan keadaan awal. Simulasikan keluar dari portal saja, periksa ketiganya, lalu lakukan hal yang sama untuk email. Catat hasil setiap perubahan.

<details>
<summary>Petunjuk | Gunakan tiga label di memori terminal</summary>

Gunakan satu jendela terminal. Bayangkan ada tiga kotak berlabel. Kotak ini disebut **variabel**. `nama=isi` menaruh tulisan di kotak, sedangkan `$nama` membaca tulisan itu. Jangan beri spasi di sekitar `=`. Ini hanya simulasi di terminal, tidak terhubung ke akun nyata.

```bash
portal=Masuk
surat=Masuk
bahasa=Indonesia
printf 'Portal: %s | Email: %s | Bahasa: %s\n' "$portal" "$surat" "$bahasa"
```

**Arti tiap baris:**

1. `portal=Masuk` menyimpan kata `Masuk` di kotak bernama `portal`.
2. `surat=Masuk` memberi status awal pada kotak `surat`, yang mewakili email.
3. `bahasa=Indonesia` menyimpan pilihan bahasa. Ketiga baris ini biasanya tidak menampilkan apa pun.
4. `printf` menampilkan satu kalimat. Tiga tempat kosong `%s` diisi berurutan oleh `"$portal"`, `"$surat"` dan `"$bahasa"`. Di dalam petik, `|` hanya garis pemisah yang ikut tampil. `\n` memulai baris baru.

Catat jumlah layanan berstatus `Masuk` sebelum mengubah kotak pertama.

```bash
portal=Keluar
printf 'Portal: %s | Email: %s | Bahasa: %s\n' "$portal" "$surat" "$bahasa"
```

**Arti tiap baris:**

1. `portal=Keluar` mengganti isi kotak `portal` saja.
2. `printf` membaca ulang ketiga kotak. Bandingkan tampilan sekarang dengan catatan awal, lalu hitung lagi layanan yang masih masuk.

```bash
surat=Keluar
printf 'Portal: %s | Email: %s | Bahasa: %s\n' "$portal" "$surat" "$bahasa"
```

**Arti tiap baris:**

1. `surat=Keluar` mengganti status email di kotak `surat`.
2. `printf` menampilkan ketiga nilai terakhir. Catat jumlah layanan yang masih masuk dan bahasa yang terlihat.

</details>

**Kreasi:** buat pengingat tiga kata untuk pengguna perpustakaan berdasarkan urutan yang kamu amati.

**Bukti praktik:** `12.5 | Jumlah yang masih masuk: ... lalu ... lalu ... | Bahasa akhir: ... | Pengingat: ...`

Sebelum mengecek, tandai keputusanmu tentang kapan komputer bisa diserahkan: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika salah satu nilai kosong, periksa ejaan nama variabel dan pastikan kamu masih di jendela terminal yang sama. Jika muncul `command not found` saat mengisi kotak, cek spasi di sekitar `=`. Mulai lagi dari tiga label awal jika membuka terminal baru.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** tiga kali menjalankan `printf`:

```text
Portal: Masuk | Email: Masuk | Bahasa: Indonesia
Portal: Keluar | Email: Masuk | Bahasa: Indonesia
Portal: Keluar | Email: Keluar | Bahasa: Indonesia
```

**Cara membaca:** satu baris adalah keadaan pada satu waktu. Bandingkan kolom yang sama dari atas ke bawah. Hitung hanya portal dan email sebagai layanan. Bahasa adalah pilihan tampilan.

**Berhasil jika** hitunganmu `2`, `1`, `0` dan bahasa tetap Indonesia. Pilihan bahasa yang masih tersimpan tidak membuktikan pengguna masih masuk. Model ini memakai dua layanan terpisah. Di layanan sungguhan, periksa status keluar masing-masing.

**Kreasi:** salah satu pengingat adalah **Keluar, Periksa, Tutup**. Kata lain boleh jika membantu pengguna mengingat tindakan yang benar.

**Praktik:** pilih Keluar di portal dan email. Pastikan keduanya menunjukkan status keluar, lalu tutup jendela browser. Jika ada masalah, tetap dampingi komputer dan minta bantuan petugas sebelum menyerahkannya. Jangan bagikan sandi atau menyimpannya di komputer bersama.

</details>

**Tantangan mandiri:** kembalikan tiga label ke keadaan awal. Kali ini Nara hanya mengganti bahasa menjadi Inggris. Ubah satu kotak, tampilkan ketiganya lagi, lalu tentukan apakah komputer sudah bisa diserahkan.

<details>
<summary>Cek tantangan mandiri</summary>

`bahasa=Inggris` mengisi ulang variabel bahasa saja. Perintah `printf` yang sama akan menampilkan `Portal: Masuk | Email: Masuk | Bahasa: Inggris`. Kedua layanan dalam simulasi masih terbuka. Ubah dua status menjadi `Keluar` dan periksa lagi sebelum menyelesaikan simulasi.

</details>

</details>

<details name="sesi-12">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: di langkah mana kamu merasa selesai?

Lihat urutan tindakanmu. Kapan kamu merasa sudah aman untuk pergi? Sebutkan tanda yang kamu gunakan untuk memastikan kedua layanan sudah keluar. Jika ada yang terlewat, jelaskan penyebabnya.

**Jawab dulu:** `12.6 | Tadi saya ... | Saya merasa selesai ketika ... | Setelah membandingkan, saya ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin sudah selesai setelah keluar dari portal. Saya hanya mengingat halaman terakhir yang dipakai dan lupa email juga terbuka. Saya akan menghitung layanan yang dipakai sejak awal."

</details>

</details>

<details name="sesi-12">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: kaitkan pengingat dengan kebiasaan

Pilih kegiatan yang mudah diingat sebelum meninggalkan meja. Jadikan itu tanda untuk melatih rutinitas keluar dari dua layanan rekaan. Siapkan cara melanjutkan jika disela teman.

**Rencanaku:** `12.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Saat merapikan buku nanti, saya akan menyebut langkah keluar dari portal dan email tanpa catatan. Kalau disela, saya sebut lagi kedua layanan agar tidak ada yang terlewat."

</details>

</details>

Rujukan: [R20 - MDN, fungsi cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) | [NCSC Inggris, penggunaan perangkat bersama](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online/protect-your-devices).

[Sebelumnya](./11-web-dan-https.md) | [Daftar sesi](../README.md) | [Lanjut ke 13: Risiko web](./13-risiko-web-owasp.md)
