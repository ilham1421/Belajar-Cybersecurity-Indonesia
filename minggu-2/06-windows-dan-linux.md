# 06. Berkas dan izin di Kali Linux

**Lab hari ini:** pilih jadwal yang disahkan guru. Uji apa yang berubah saat izin tulis pada salinanmu dicabut lalu dikembalikan.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal di `bahan-lab`, [jadwal draf](../bahan-lab/draf/jadwal.txt) dan [jadwal resmi](../bahan-lab/resmi/jadwal.txt). Pakai `diff` untuk membandingkan isi, `stat` untuk melihat izin, dan `chmod` untuk mengubah izin salinan.

<details open name="sesi-06">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: lemari arsip

Di lemari sekolah ada dua lembar bertuliskan "Jadwal". Satu ada di map kelas, satu di map tata usaha. Kalau diminta mengambil salah satunya, apa yang kamu butuhkan selain tulisan di lembar itu?

## 2. Inti berkas dan izin

- **Windows** di laptop dan **Kali** di mesin virtual mengatur berkas masing-masing. Salinan di Home Kali terpisah dari bahan di CD.
- **Nama berkas** bisa sama meskipun versi dan isinya berbeda.
- **Jalur** (*path*) menunjukkan urutan folder menuju berkas. Di contoh ini, `>` berarti "lalu buka".
- **Izin baca** untuk melihat isi, **izin tulis** untuk menyimpan perubahan. **Pemilik berkas** adalah akun yang tercatat sebagai pemiliknya. Saat kamu membuat salinan baru di Home, biasanya akunmu yang menjadi pemilik.

**Pindai cepat:** izin mana yang dibutuhkan untuk menyimpan perubahan?

## 3. Temukan pola: dua jadwal bernama sama

Di bagian Unduhan, `jadwal.pdf` berisi jam masuk 08.00. Di Dokumen > Kelas, `jadwal.pdf` berisi jam masuk 09.00. Nara mengubah nama berkas di Unduhan. Nama berkas di Kelas tetap sama.

Apa yang bisa kamu simpulkan tentang kedua berkas itu? Buat aturan untuk memberi tahu teman **berkas mana** yang harus dibuka. Apakah informasi ini sudah cukup untuk menentukan versi terbaru?

**Jawab dulu:** `06.3 | Saya menyebut ... karena ... | Untuk tahu versi terbaru, saya perlu ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** izin tulis.

Dalam cerita ini ada dua salinan berbeda. Nama saja belum cukup. Sebutkan jalur dan nama berkas, misalnya `Dokumen > Kelas > jadwal.pdf`. Jam masuk yang lebih siang tidak berarti dokumennya lebih baru. Minta acuan dari guru atau periksa penanda versi resmi.

<details>
<summary>Pendalaman opsional: folder, terminal, dan izin di Windows serta Linux</summary>

Di Windows, kamu bisa menjelajahi folder lewat File Explorer. Di Kali, pengelola berkas dan terminal bisa menunjuk berkas yang sama. Pastikan kamu membuka terminal di folder yang benar.


### Membaca letak dan izin berkas

Urutan folder menuju suatu berkas disebut **jalur** atau *path*. Di Windows, alamat folder sering dimulai dengan huruf penyimpanan seperti `D:`. Di Linux, folder tersusun dari satu titik awal yang disebut akar. Di kedua sistem, caranya sama saat membaca diagram: mulai dari bagian paling atas, lalu ikuti cabang ke dalam.

- **Baca** pada berkas berarti boleh melihat isinya.
- **Tulis** pada berkas berarti boleh menyimpan perubahan ke isinya.
- **Administrator** di Windows dan akun **root** di Linux punya wewenang pengelolaan yang luas. Kesalahan dengan wewenang itu bisa berdampak pada pengguna lain. Untuk pekerjaan biasa, gunakan izin akun biasa jika sudah cukup.

### Contoh dikerjakan

Perhatikan cabang di bawah. Nama yang menjorok lebih jauh berada di dalam folder di atasnya. Diagram ini memakai isi folder rekaan, jadi kamu tidak perlu mencarinya di laptop.

```text
Folder pribadi Nara
|-- Dokumen
|   |-- Kelas
|   |   `-- jadwal.pdf
|   `-- catatan.txt
`-- Unduhan
    `-- jadwal.pdf
```

Cari `catatan.txt`. Posisinya sejajar dengan `Kelas`. Artinya, keduanya berada langsung di dalam `Dokumen`. Nara tidak perlu masuk ke `Kelas` untuk membuka catatan.

> Contoh jawaban: Folder pribadi Nara > Dokumen > catatan.txt. Tanda `>` di sini berarti "lalu buka", bukan perintah yang perlu diketik di terminal.

</details>

</details>

</details>

<details name="sesi-06">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: cari lalu putuskan

**Tanpa melihat catatan**, gunakan pohon folder baru ini. Guru meminta Nara membaca `tugas.txt` di dalam `Kelompok`, bukan di `Unduhan`. Nara hanya diberi izin baca pada berkas tersebut.

```text
Nara
|-- Dokumen
|   `-- Kelompok
|       `-- tugas.txt
`-- Unduhan
    `-- tugas.txt
```

Tuliskan jalur yang benar, lalu putuskan apakah Nara bisa membaca dan menimpa isinya dengan perubahan baru.

**Jawab dulu:** `06.4 | Jalur: ... | Membaca: ... | Menimpa: ... karena ...`

<details>
<summary>Cek jawaban tahap 4</summary>

Jalurnya `Nara > Dokumen > Kelompok > tugas.txt`. Nara boleh membaca. Ia tidak boleh menimpa isi berkas karena izin tulis tidak diberikan. Mengetahui letak berkas dan mendapat izin mengubahnya adalah dua hal berbeda.

</details>

</details>

<details name="sesi-06">
<summary>Tahap 5 | Lab praktik: bandingkan jadwal dan uji izin tulis</summary>

## 5. Lab praktik: jadwal mana yang siap dicetak?

**Analisis:** guru hanya mengizinkan jadwal yang sudah disahkan untuk dicetak. Apakah nomor versi paling besar cukup untuk memilihnya? Sebelum menguji izin, duga apakah kamu masih bisa membaca salinan jika izin tulisnya dicabut.

**Praktik di Kali:** coba dulu dengan alat di atas. Gunakan `diff` untuk memeriksa versi, status, jam, ruang dan satu baris yang tetap sama. Buat berkas latihan baru di Home dari isi jadwal pilihanmu.

Pada **salinanmu saja**, amati izin pemilik dengan `stat`. Gunakan `chmod` untuk melepas izin tulis, baca kembali isi berkas, lalu kembalikan izin tulis dan periksa lagi. Jangan mengubah izin folder, berkas sumber atau berkas sistem.

<details>
<summary>Petunjuk | Membandingkan dan membaca tanda izin</summary>

```bash
diff -u draf/jadwal.txt resmi/jadwal.txt
```

**Artinya:** `diff` membandingkan dua berkas tanpa mengubahnya. `-u` menampilkan perbedaan beserta baris di sekitarnya. Setelah judul berkas, baca tanda di awal setiap baris isi: `-` untuk versi pertama (`draf`), `+` untuk versi kedua (`resmi`), dan spasi untuk baris yang sama.

Setelah memilih, buat salinan kerja dan lihat izin awalnya.

```bash
lab=$(mktemp -d "$HOME/nara06-XXXXXX")
cat resmi/jadwal.txt > "$lab/contoh.txt"
stat -c '%A' "$lab/contoh.txt"
```

**Arti tiap baris:**

1. `mktemp -d` membuat folder baru di `$HOME` (Home kamu). Enam `X` diganti karakter acak. `lab=$(...)` menyimpan alamatnya agar bisa dipakai lewat `$lab`.
2. `cat` membaca jadwal resmi. `>` menulis isinya ke `contoh.txt` di folder baru. Hanya salinan ini yang akan kamu ubah izinnya.
3. `stat` menampilkan informasi berkas. `-c` memilih format dan `'%A'` meminta jenis berkas beserta tanda izinnya.

Lewati karakter pertama yang menunjukkan jenis berkas. Tiga karakter berikutnya adalah izin pemilik: `r` berarti baca, `w` berarti tulis, `x` berarti jalankan, dan `-` berarti izin di posisi itu tidak diberikan. **Jika tidak ada `w` pada izin pemilik, berhenti** dan periksa apakah itu salinan baru di Home.

```bash
chmod u-w "$lab/contoh.txt"
stat -c '%A' "$lab/contoh.txt"
cat "$lab/contoh.txt"
```

**Arti tiap baris:**

1. `chmod` mengubah izin. Baca `u-w` dari kiri: untuk pemilik berkas (`u`), cabut (`-`) izin menulis (`w`). Jika berhasil, biasanya tidak ada tulisan di layar.
2. `stat -c '%A'` menampilkan izin setelah perubahan. Bandingkan posisi `w` dengan tampilan awal.
3. `cat` mencoba membaca isi `contoh.txt`. Perhatikan apakah teksnya masih tampil.

Kembalikan izin tulis pada salinan yang sama.

```bash
chmod u+w "$lab/contoh.txt"
stat -c '%A' "$lab/contoh.txt"
```

**Arti tiap baris:**

1. `chmod u+w` menambahkan (`+`) kembali izin tulis (`w`) untuk pemilik (`u`).
2. `stat -c '%A'` menampilkan izin terakhir. Cocokkan tiga tanda izin pemilik dengan yang pertama kamu catat.

</details>

**Kreasi:** tulis petunjuk satu kalimat agar temanmu menemukan berkas yang disahkan tanpa meminta hak admin.

**Bukti praktik:** `06.5 | Versi dan jalur pilihan: ... | Jam/ruang: ... | Yang tetap: ... | Izin pemilik awal/tengah/akhir: ... | Saat dibaca: ... | Petunjuk: ...`

Sebelum mengecek, tandai caramu memilih jadwal resmi: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika `chmod` tidak mencetak apa pun, lihat baris `stat` sesudahnya. Jika tanda `w` seolah tidak berubah, pastikan kamu membaca tiga karakter tepat setelah karakter pertama. Periksa juga bahwa semua perintah izin menunjuk ke `"$lab/contoh.txt"`. Jika lokasinya meragukan, berhenti. Jangan mengubah izin jadwal asli.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** tiga kali membaca izin salinan, dari awal sampai akhir:

```text
-rw-r--r--
-r--r--r--
-rw-r--r--
```

**Cara membaca:** tanda `-` paling kiri menandakan berkas biasa. Lihat tiga tanda setelahnya: `rw-`, lalu `r--`, lalu `rw-`. Izin baca `r` tetap ada ketika `w` hilang. Enam tanda terakhir untuk kelompok dan pengguna lain bisa berbeda di Kali milikmu.

**Berhasil jika** hari Senin muncul di kedua berkas. Versi 3 masih menunggu persetujuan. `resmi/jadwal.txt` memuat versi 2 yang disahkan, pukul 08.00 di ruang B.

Isi masih bisa dibaca di tengah percobaan. Mencabut izin menulis isi berkas tidak otomatis mencegah penghapusan atau penggantian berkas di folder yang bisa ditulis.

</details>

**Tantangan mandiri:** balik urutan dua nama berkas pada `diff -u`. Letakkan jadwal resmi lebih dulu. Catat tanda di depan kedua baris `Ruang:`. Apakah tanda itu menentukan jadwal mana yang disahkan?

<details>
<summary>Cek tantangan mandiri</summary>

`diff -u` membandingkan isi beserta baris di sekitarnya. Dengan urutan baru, `-Ruang: B` berasal dari berkas pertama dan `+Ruang: C` dari berkas kedua. Tanda berubah karena urutan pembanding berubah. Untuk memilih jadwal, lihat status pengesahan.

</details>

</details>

<details name="sesi-06">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: dari mana kamu tahu versinya benar?

Periksa petunjuk yang kamu tulis untuk teman. Bagian mana yang membantunya menemukan berkas? Bagian mana yang membuktikan bahwa guru mengesahkan versi itu? Nilai lagi keyakinanmu.

**Jawab dulu:** `06.6 | Tadi saya ... | Dasar pilihan saya: ... | Saya pertahankan atau perbaiki ... karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin karena nama berkasnya memuat kata 'final'. Saya belum mencocokkan versinya dengan pengumuman guru. Saya akan menambahkan langkah itu."

</details>

</details>

<details name="sesi-06">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: buat petunjuk yang bisa dipakai ulang

Pilih waktu untuk membuat kartu kecil berisi dua pemeriksaan sebelum mencetak. Tentukan di mana kamu akan menyimpannya agar mudah ditemukan saat dibutuhkan. Pakai berkas rekaan.

**Rencanaku:** `06.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sebelum menutup buku, saya akan menulis 'jalur berkas' dan 'versi yang disahkan' di halaman depan. Jika tidak membawa buku, saya tulis di catatan belajar di HP."

</details>

</details>

Rujukan: [R42 - GNU, izin berkas dan chmod](https://www.gnu.org/software/coreutils/manual/html_node/chmod-invocation.html) | [R13 - Ubuntu, jalur berkas di Linux](https://ubuntu.com/desktop/docs/en/26.04/tutorial/the-linux-command-line-for-beginners/).

[Sebelumnya](../minggu-1/05-login-dan-izin.md) | [Daftar sesi](../README.md) | [Lanjut ke 07: Malware dan pembaruan](./07-malware-dan-pembaruan.md)
