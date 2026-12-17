# 00. Menyalin bahan praktikum ke Kali Linux

**Tujuan:** cukup sekali menyalin folder `bahan-lab`. Setelah itu kamu bisa berlatih di Kali tanpa memasang CD virtual lagi. Materi 00 adalah persiapan, di luar 20 sesi utama.

- **Sudah menyalin folder ke Kali?** Jangan salin lagi. Langsung [cek salinan](#cek-salinan).
- **Belum menyalin?** Ikuti [cara menyalin folder](#salin-folder).

**Alat dan bahan:** Kali Linux di VirtualBox, pengelola berkas Thunar dan [folder bahan-lab](./bahan-lab/). Kalau ingin didampingi, ketik `Mulai 00`. Kita jalankan satu langkah setiap kali.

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

**1. Buka folder lokal.** Masuk ke `bahan-lab` yang kamu salin di Kali, bukan yang ada di bawah `NARA_BASIC`. Klik kanan area kosong di dalam folder, pilih **Open Terminal Here**, lalu jalankan:

```bash
pwd
```

`pwd` menunjukkan lokasi terminal. Jika nama pengguna `kali`, Home biasanya `/home/kali`, sehingga hasilnya `/home/kali/bahan-lab`. Kalau kamu memang menyimpan di `/kali/bahan-lab`, gunakan lokasi itu saja. Keduanya jalur berbeda. Jika masih terlihat `/run/media/kali/NARA_BASIC/`, kamu sedang membuka CD. Kembali ke salinan lokal.

**2. Periksa isinya.** Jalankan satu baris setiap kali. `ls` menampilkan isi folder saat ini. Baris kedua menampilkan isi dua subfolder.

```bash
ls
ls draf resmi
```

| Lokasi | Bahan yang harus ada |
| --- | --- |
| `bahan-lab` | `rapor.txt`, `pameran.txt`, `perawatan.txt`, `kelas.pcapng`, `izin.csv`, `jaringan.csv`, `kelas.csv`, `riwayat.csv`, `verifikasi.csv`, `web.csv` |
| `draf` | `jadwal.txt`, `permintaan.txt` |
| `resmi` | `jadwal.txt` |

Totalnya **13 berkas**: 10 di luar, 2 di `draf`, 1 di `resmi`. Jika ada yang kurang, salin hanya berkas yang hilang ke tempat yang sesuai. Jangan menimpa pekerjaanmu.

**3. Buktikan salinan bisa dipakai.** Jika CD masih terpasang, tutup jendela yang membaca CD lalu klik ikon **Eject** di samping `NARA_BASIC`. Di terminal folder lokal, baca baris pertama rapor:

```bash
head -n 1 rapor.txt
```

**Bukti praktik:** `00.5 | Lokasi: lokal/CD | Jumlah berkas: ... | Dua jadwal terpisah: ... | Baris pertama: ... | yakin/ragu`

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** 13 bahan tersedia, kedua jadwal berada di folder berbeda, dan `Jadwal libur: Senin` tetap terbaca tanpa CD. Jika muncul `No such file or directory`, periksa lagi lokasi terminal dan ejaan nama berkas. Jangan kirim jalur pribadi.

</details>

## 6. Metakognisi

`00.6 | Tadi saya mengira ... | Bukti yang membuat saya yakin atau berubah pikiran: ...`

## 7. Manajemen diri

Saat memulai sesi berikutnya, buka terminal dari **salinan lokal yang sama**. Biarkan bahan asli tetap utuh. Hasil praktik disimpan terpisah di Home sesuai petunjuk setiap sesi.

`00.7 | Kapan mulai sesi 01: ... | Jika lupa lokasi folder, saya akan ...`

Rujukan: [R41 - Oracle VirtualBox, CD virtual dan penyimpanan](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html).

[Daftar sesi](./README.md) | [Lanjut ke 01: Melindungi rapor Nara](./minggu-1/01-risiko-dan-cia.md)
