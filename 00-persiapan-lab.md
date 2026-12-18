# 00. Menyiapkan bahan dan membaca terminal Kali Linux

**Tujuan:** salin folder `bahan-lab` sekali, kenali bagian terminal yang perlu kamu ketik, lalu buktikan bahwa bahan tetap bisa dibaca tanpa CD virtual. Materi 00 adalah persiapan, di luar 20 sesi utama.

- **Sudah menyalin folder ke Kali?** Jangan salin lagi. Langsung [cek salinan](#cek-salinan).
- **Belum menyalin?** Ikuti [cara menyalin folder](#salin-folder).
- **Sedang praktik dan tersangkut?** Lihat [cara membaca terminal](#membaca-terminal-kali) atau [arti pesan kesalahan](#jika-perintah-bermasalah).

**Alat dan bahan:** Kali Linux di VirtualBox, pengelola berkas Thunar dan [folder bahan-lab](./bahan-lab/). Kalau ingin didampingi, ketik `Mulai 00`. Kita jalankan satu langkah setiap kali.

<details>
<summary>Pertama kali membuka lab: mana Windows, mana Kali?</summary>

- **Windows** menjalankan aplikasi VirtualBox. Buka **VirtualBox Manager**, pilih mesin Kali yang sudah disiapkan, lalu klik **Start**. Kalau desktop Kali sudah terlihat, tidak perlu menjalankannya lagi.
- **Mesin virtual** (*virtual machine*, disingkat **VM**) adalah komputer yang dijalankan lewat aplikasi. Di sini, yang berjalan di dalam jendela VirtualBox adalah Kali Linux. Klik di dalam jendela itu sebelum mengetik.
- **Thunar** adalah pengelola berkas di Kali, seperti File Explorer di Windows. Cari **File Manager** atau **Thunar** di menu aplikasi Kali. Pilih lokasi di panel kiri, lihat isinya di kanan dan periksa alamat folder di bagian atas. **Home** adalah folder pribadimu di Kali.
- **ISO** adalah berkas yang berisi salinan isi sebuah cakram. VirtualBox bisa membukanya seperti CD. Di sini `NARA_BASIC` adalah nama CD dan `bahan-lab` adalah folder di dalamnya.

Windows dan Kali punya tempat penyimpanan masing-masing. Menemukan berkas di Windows saja belum membuktikan berkas itu sudah ada di disk Kali.

</details>

<details>
<summary>Tahap 1-3 | Bedakan membuka CD dan menyalin berkas</summary>

## 1. Analogi: buku pinjaman

Membuka CD seperti membaca buku pinjaman. Menyalin folder seperti membuat fotokopi. Setelah buku dikembalikan, fotokopinya masih ada.

## 2. Inti persiapan

- **Mount** membuat isi CD bisa dibuka di Kali.
- **Hanya baca** berarti isi CD bisa dibaca dan disalin, tetapi tidak bisa diedit di sana.
- **Salinan lokal** tersimpan di disk Kali dan tetap tersedia setelah CD dilepas.

**Pindai cepat:** cari istilah yang menjelaskan mengapa isi CD tidak bisa diedit.

## 3. Temukan pola

Nara melihat dua folder bernama `bahan-lab`. Satu berada di `NARA_BASIC`, satu lagi di Home. Setelah CD dilepas, folder mana yang masih bisa dibuka? Tentukan cara membedakannya sebelum mencoba.

**Jawab dulu:** `00.3 | Yang tetap ada: ... | Petunjuknya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** hanya baca. Salinan di Home tetap ada. Periksa lokasi folder, bukan hanya namanya. Ikon gembok pada CD tidak berarti CD belum terpasang.

</details>
</details>

<details>
<summary>Tahap 4 | Tantangan ingatan</summary>

## 4. Dua jadwal bernama sama

Tanpa melihat catatan, jelaskan kenapa kamu perlu menyalin folder `bahan-lab` utuh saat `draf` dan `resmi` sama-sama berisi `jadwal.txt`.

**Jawab dulu:** `00.4 | Jika kedua jadwal dicampur: ... | Cara saya menjaganya: ...`

<details>
<summary>Cek jawaban tahap 4</summary>

Menaruh kedua jadwal di lokasi yang sama bisa membuat satu versi tertimpa. Menyalin folder induk sekaligus mempertahankan letak masing-masing versi.

</details>
</details>

## 5. Lab praktik: gunakan salinan lokal

**Analisis:** lihat dari mana kamu membuka `bahan-lab`. Sebelum melepas CD, duga apakah kamu masih bisa membaca rapor setelahnya. Catat alasanmu.

### Salin folder

1. Jika `NARA_BASIC` sudah terlihat di Thunar, buka CD itu. Jika belum, di jendela VirtualBox pilih **Devices > Optical Drives > Choose a disk file...**, pilih [Lab-Basic-Kali.iso](./Lab-Basic-Kali.iso) dari Windows, lalu buka `NARA_BASIC` di Kali.
2. **Klik sekali** folder biru `bahan-lab` sampai terpilih. Jangan masuk ke dalamnya. Tekan **Ctrl+C** untuk menyalin folder beserta isinya. Jangan gunakan **Ctrl+X**.
3. Di panel kiri Thunar, klik **kali** di bawah **Places**, atau tekan **Alt+Home** untuk membuka Home. Jika `bahan-lab` sudah ada, jangan timpa atau gabungkan. Lanjut ke pemeriksaan.
4. Jika belum ada, tekan **Ctrl+V** di Home. Tunggu sampai penyalinan selesai. Tidak perlu membuat folder induk lain.

<details>
<summary>Jika CD tidak muncul</summary>

Kalau kamu sudah bisa menyalin [folder bahan-lab](./bahan-lab/) dari Windows ke Kali, gunakan cara itu saja. ISO hanya pilihan untuk membawa bahan.

Jika VM tidak memiliki drive optik, matikan Kali secara normal. Di VirtualBox pilih VM Kali, buka **Settings > Storage** dan tambahkan **Optical Drive** untuk ISO latihan. Jangan mengganti hard disk virtual. Jika ragu, kirim `00 | CD tidak muncul`.

</details>

### Cek salinan

Keempat perintah di bawah ini hanya membaca informasi. Baca artinya dulu, lalu jalankan satu baris setiap kali.

**1. Buka folder lokal.** Di Thunar (pengelola berkas Kali), masuk ke `bahan-lab` yang kamu salin di Kali, bukan yang ada di bawah `NARA_BASIC`. Klik kanan area kosong di dalam folder, pilih **Open Terminal Here** (buka terminal di sini). Terminal adalah jendela tempat kamu mengetik perintah dan membaca hasilnya.

#### Membaca terminal Kali

Ketik hanya `pwd` lalu tekan **Enter**. Tidak perlu mengetik nama pengguna atau tanda `$`.

```bash
pwd
```

**Artinya:** `pwd` singkatan dari *print working directory*. Dalam bahasa sehari-hari, "Tunjukkan alamat lengkap folder tempat saya berada sekarang." Kata *print* di sini berarti menampilkan tulisan di terminal.

Contoh layar yang disederhanakan. Warna, tanda, dan jumlah baris di Kali bisa berbeda:

```text
kali@kali:~/bahan-lab$ pwd
/home/kali/bahan-lab
kali@kali:~/bahan-lab$
```

- Sebelum `pwd` ada **prompt**, tanda terminal siap menerima perintah. Pada contoh ini `kali@kali` berarti `pengguna@komputer`. `~/bahan-lab` adalah folder kerja saat ini.
- Baris kedua adalah **hasil**. Jangan ketik ulang baris itu.
- Prompt muncul lagi berarti terminal siap menerima perintah berikutnya. Perintah yang selesai belum tentu berhasil. Periksa juga pesan atau hasilnya.

Jika nama pengguna `kali`, Home biasanya `/home/kali`, sehingga hasilnya `/home/kali/bahan-lab`. Kalau kamu memang menyimpan di `/kali/bahan-lab`, gunakan lokasi itu saja. Keduanya jalur berbeda. Jika masih terlihat `/run/media/kali/NARA_BASIC/`, kamu sedang membuka CD. Kembali ke salinan lokal.

<details>
<summary>Cara menyalin teks, menempel, dan membatalkan ketikan</summary>

Di Thunar, **Ctrl+C** menyalin berkas. Di kebanyakan terminal Kali, pilih teks lalu tekan **Ctrl+Shift+C** untuk menyalin dan **Ctrl+Shift+V** untuk menempel. Jika berbeda, gunakan menu klik kanan. Kalau teks dari Windows tidak bisa ditempel di Kali, ketik satu baris secara manual.

Di terminal, **Ctrl+C** biasanya membatalkan baris yang sedang diketik atau menghentikan perintah yang berjalan. Ini tidak membatalkan perubahan yang sudah tersimpan. Jika muncul `quote>` atau `dquote>` karena petik belum ditutup, tekan **Ctrl+C**, lalu ketik ulang dengan petik lurus yang berpasangan.

</details>

<details>
<summary>Arti /, ~, $HOME, titik dan dua titik pada alamat berkas</summary>

**Jalur** (*path*) adalah alamat berkas atau folder. Misalkan sekarang kamu berada di `/home/kali/bahan-lab`.

| Tulisan | Bacanya |
| --- | --- |
| `/` | Di awal jalur, mulai dari akar penyimpanan Linux. Di tengah, pisahkan nama folder. |
| `~` atau `$HOME` | Folder pribadi pengguna. Dalam contoh ini, `/home/kali`. |
| `.` | Folder saat ini, yaitu `bahan-lab`. |
| `..` | Naik satu tingkat. Dari dalam `draf`, ini berarti kembali ke `bahan-lab`. |
| `draf/jadwal.txt` | Jalur relatif: mulai dari folder saat ini, buka `draf`, lalu cari `jadwal.txt`. |
| `/home/kali/bahan-lab/draf/jadwal.txt` | Jalur absolut: mulai dari akar. Alamat ini tidak bergantung pada folder tempat terminal dibuka. |

Menulis `rapor.txt` saja berarti mencari berkas di folder saat ini, bukan di seluruh komputer. Di disk Kali, `Rapor.txt` dan `rapor.txt` biasanya dua nama berbeda. Perhatikan juga spasi dan huruf besar pada perintah.

</details>

<details>
<summary>Arti simbol saat mulai mengetik perintah</summary>

- **Spasi** memisahkan bagian perintah. Di `head -n 1`, tanda `-` mengawali pilihan tambahan (opsi), yaitu `-n`. Setiap perintah bisa punya arti opsi yang berbeda.
- `$` di akhir prompt tidak diketik. Di dalam perintah, `$HOME` atau `$lab` berarti baca nilai yang disimpan dengan nama itu. Nama seperti `lab` disebut **variabel**, seperti kotak berlabel. `lab=` mengisi kotak dan `$(...)` mengambil hasil perintah di dalam kurung.
- `'...'` menjaga teks tetap apa adanya. `"..."` juga menjaga spasi tetap satu bagian, tetapi masih mengizinkan pembacaan nilai seperti `"$HOME"`.
- `|` (garis tegak, disebut *pipe*) di antara perintah meneruskan hasil dari kiri ke kanan. `>` sebelum nama berkas menulis hasil ke sana. **Isi lama bisa hilang walau perintah gagal.** Gunakan hanya tujuan baru yang diminta di lab.
- Pada pola pencarian seperti `'^Jadwal'`, tanda `^` berarti awal baris. Tanda `>` pada menu seperti **File > Open** berarti urutan klik. Lihat letak simbolnya sebelum menafsirkan artinya.

</details>

**2. Periksa isinya.** Lihat isi folder utama, lalu dua folder di dalamnya.

```bash
ls
ls draf resmi
```

**Arti tiap baris:**

1. `ls` (huruf L kecil lalu S kecil) berasal dari *list* (buat daftar). Tanpa nama folder, `ls` menampilkan nama berkas dan folder yang tidak tersembunyi di lokasi sekarang.
2. `ls draf resmi` berarti "Tampilkan isi folder `draf` dan `resmi`." Spasi memisahkan dua nama folder. Di hasilnya, lihat daftar di bawah `draf:` dan `resmi:`. Kamu tetap di folder utama.

| Lokasi | Bahan yang harus ada |
| --- | --- |
| `bahan-lab` | `rapor.txt`, `pameran.txt`, `perawatan.txt`, `kelas.pcapng`, `izin.csv`, `jaringan.csv`, `kelas.csv`, `riwayat.csv`, `verifikasi.csv`, `web.csv` |
| `draf` | `jadwal.txt`, `permintaan.txt` |
| `resmi` | `jadwal.txt` |

Totalnya **13 berkas**: 10 di folder utama, 2 di `draf`, 1 di `resmi`. Jangan ikut menghitung nama kedua folder. Akhiran `.txt` menandai teks biasa, `.csv` adalah tabel teks yang di latihan ini memakai koma sebagai pemisah, dan `.pcapng` adalah rekaman data jaringan untuk dibuka di Wireshark pada sesi 09.

**3. Buktikan salinan bisa dipakai.** Jika CD masih terpasang, tutup jendela yang membaca CD lalu klik ikon **Eject** di samping `NARA_BASIC`. Di terminal folder lokal, baca baris pertama rapor:

```bash
head -n 1 rapor.txt
```

**Artinya:** "Tampilkan satu baris paling atas dari `rapor.txt`."

- `head` membaca dari awal berkas.
- `-n` menentukan jumlah baris yang ingin ditampilkan.
- `1` berarti cukup satu baris.
- `rapor.txt` adalah nama berkas yang dibaca. Baris lain tetap ada meski tidak ditampilkan.

#### Jika perintah bermasalah

Berhenti pada langkah yang bermasalah. Cocokkan pesan di layar, lalu perbaiki satu hal dulu. Jangan menambahkan `sudo` untuk memaksa perintah berjalan dengan hak administrator.

| Pesan atau gejala | Artinya dan langkah pertama |
| --- | --- |
| `command not found` | Terminal tidak menemukan perintah. Periksa ejaan kata pertama, spasi dan apakah kamu ikut menyalin tanda prompt. Pastikan kamu berada di terminal Kali. |
| `No such file or directory` | Berkas atau folder tidak ditemukan di alamat itu. Gunakan `pwd` untuk melihat lokasi dan `ls` untuk mencocokkan nama, termasuk huruf besar. |
| `Permission denied` | Operasi ditolak. Pastikan kamu memakai salinan latihan milikmu. Jika masih ditolak, berhenti dan minta bantuan, jangan mengubah izin sistem. |
| `Read-only file system` | Lokasi hanya bisa dibaca. Pastikan tujuan penulisan ada di folder kerja baru di Home, bukan CD. |
| Prompt kembali tanpa tulisan | Beberapa perintah memang tidak mencetak hasil. Misalnya, membuat folder bisa berhasil tanpa pesan. Periksa hasil yang diminta langkah berikutnya sebelum menyimpulkan. |

Kalau perlu bantuan, cukup kirim `Nomor sesi dan langkah | Yang saya harapkan ... | Pesan yang muncul ...`. Samarkan nama pengguna dan jalur pribadi.

**Bukti praktik:** `00.5 | Lokasi: lokal/CD | Jumlah berkas: ... | Dua jadwal terpisah: ... | Baris pertama: ... | yakin/ragu`

<details>
<summary>Jika hasil berbeda</summary>

Jika `ls` hanya menampilkan `bahan-lab`, kamu mungkin masih satu tingkat di atasnya. Buka folder itu di Thunar lalu pilih **Open Terminal Here** lagi. Jika hanya satu jadwal yang muncul, periksa kedua folder secara terpisah. Salin hanya berkas yang hilang dari sumber ke tempatnya, jangan timpa pekerjaanmu.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** dari `ls draf resmi`:

```text
draf:
jadwal.txt  permintaan.txt

resmi:
jadwal.txt
```

**Cara membaca:** nama sebelum `:` menunjukkan folder asal. Ada dua jadwal terpisah walau namanya sama. Jarak antarnama bisa berbeda.

**Berhasil jika** 13 bahan tersedia, kedua jadwal terpisah, dan perintah terakhir tetap menampilkan `Jadwal libur: Senin` setelah CD dilepas. Itu membuktikan kamu tidak bergantung pada CD untuk membaca rapor.

</details>

**Tantangan mandiri:** buka terminal kedua dari dalam `draf`. Tanpa memindahkan berkas, gunakan `pwd` dan `ls` untuk memeriksa lokasi. Tampilkan baris pertama rapor dari sana. Petunjuk kecil: rapor ada satu tingkat di atas `draf`.

<details>
<summary>Cek tantangan mandiri</summary>

`pwd` berakhir dengan `bahan-lab/draf`. Di sini `ls` tidak menampilkan rapor. Gunakan `head -n 1 ../rapor.txt`: baca satu baris dari atas (`head -n 1`) pada berkas di folder induk (`../`). Hasilnya tetap `Jadwal libur: Senin`. Tutup terminal kedua dan gunakan kembali terminal di `bahan-lab`.

</details>

## 6. Metakognisi

`00.6 | Tadi saya mengira ... | Bukti yang membuat saya yakin atau berubah pikiran: ...`

## 7. Manajemen diri

Saat memulai sesi berikutnya, buka terminal dari **salinan lokal yang sama**. Biarkan bahan asli tetap utuh. Hasil praktik disimpan terpisah di Home sesuai petunjuk setiap sesi.

`00.7 | Kapan mulai sesi 01: ... | Jika lupa lokasi folder, saya akan ...`

Rujukan: [R41 - Oracle VirtualBox, CD virtual dan penyimpanan](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html).

[Daftar sesi](./README.md) | [Lanjut ke 01: Melindungi rapor Nara](./minggu-1/01-risiko-dan-cia.md)
