# 10. Wi-Fi dan perangkat pintar

**Lab hari ini:** saring daftar perangkat kafe rekaan untuk memisahkan kelompok tamu dari perangkat usaha.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal di `bahan-lab`, `grep`, `cut` dan [inventaris kafe](../bahan-lab/jaringan.csv).

<details open name="sesi-10">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: kunci ruang tamu

Tamu yang ingin duduk di ruang depan tidak memerlukan kunci lemari arsip atau wewenang mengganti semua kunci rumah. Kamu bisa memberi akses ke ruang tertentu saja.

## 2. Inti jaringan rumah

- **Sandi Wi-Fi** untuk bergabung. **Sandi admin router** untuk mengubah pengaturan jaringan.
- **Jaringan tamu** bisa disetel terpisah dari perangkat rumah.
- **WPA3 Personal** adalah pilihan yang lebih kuat untuk perangkat yang mendukungnya. Beberapa perangkat lama masih memakai **WPA2 dengan AES**.
- **IoT** (*Internet of Things*) mencakup benda seperti kamera atau lampu yang terhubung ke jaringan. Perangkat ini juga punya pengaturan dan pembaruan.

**Pindai cepat:** cari jenis sandi yang dipakai untuk mengubah pengaturan jaringan.

## 3. Temukan pola: printer yang tertinggal

Nara membaca tabel kemampuan perangkat di buku petunjuk router. Anggap HP mendukung kedua standar, sedangkan printer hanya mendukung WPA2 dengan AES.

| Mode | HP | Printer |
| --- | --- | --- |
| Hanya WPA3 | Tersambung dengan WPA3 | Tidak tersambung |
| Transisi WPA2/WPA3 | Tersambung dengan WPA3 | Tersambung dengan WPA2 |
| Hanya WPA2 dengan AES | Tersambung dengan WPA2 | Tersambung dengan WPA2 |

Jika kedua perangkat harus bisa digunakan, pilihan mana yang tetap memberi HP perlindungan terkuat yang didukungnya? Simpulkan aturan memilih mode jika kemampuan perangkat berbeda.

**Jawab dulu:** `10.3 | Pilihan: ... | Bukti dari tabel: ... | Aturan saya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** sandi admin router.

Mode transisi memenuhi dua kebutuhan dalam contoh. Printer tetap bisa terhubung, sementara HP memakai WPA3. Pilih mode terkuat yang cocok dengan perangkat yang diperlukan. Kalau semua sudah mendukung WPA3, mode campuran tidak lagi diperlukan.

Kalau tamu hanya ingin mengirim pesan lewat internet, ia tidak perlu bisa mengubah pengaturan rumah. **Jaringan tamu** menyediakan sambungan tersendiri untuk pengunjung. Jika pemisahan jaringan diaktifkan, akses tamu ke perangkat rumah juga bisa dibatasi.

<details>
<summary>Pendalaman opsional: perlindungan Wi-Fi dan kamera</summary>

### Membaca pilihan keamanan Wi-Fi

WPA adalah keluarga aturan perlindungan Wi-Fi. Salah satu fungsinya adalah **enkripsi**, yaitu menyandikan data agar tidak mudah dibaca pihak lain selama dikirim lewat sambungan nirkabel.

| Pilihan pada router | Kapan dipertimbangkan |
| --- | --- |
| Terbuka tanpa enkripsi | Tidak memberi perlindungan WPA pada sambungan. Hindari untuk jaringan pribadi. |
| WPA2 Personal dengan AES | Pilihan untuk perangkat lama yang belum mendukung WPA3. AES adalah cara penyandian datanya. |
| WPA2/WPA3 Transisi | Untuk campuran perangkat. Perangkat yang mendukung bisa memakai WPA3, yang lebih lama masih bisa memakai WPA2. |
| WPA3 Personal | Pilih jika router dan semua perangkat mendukungnya. Perlindungan saat perangkat bergabung lebih kuat dibandingkan WPA2. |

Kamera dan lampu yang terhubung ke jaringan adalah contoh **IoT** (*Internet of Things*), yaitu benda sehari-hari yang bisa bertukar data. Perlindungan Wi-Fi tidak menentukan siapa yang boleh menonton rekaman di aplikasi kamera. Periksa juga izin akun dan pembaruan perangkatnya.

Di luar rumah, nama Wi-Fi yang tampil di HP hanyalah label. Konfirmasikan jaringan yang disediakan tempat tersebut. Jika ada dua pilihan yang tak bisa dibedakan, data seluler bisa menjadi pilihan lebih aman.

</details>

</details>

</details>

<details name="sesi-10">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: rumah tanpa printer lama

**Tanpa melihat catatan**, pilih mode perlindungan, jenis akses tamu, dan aturan kamera. Jawab dari cerita saja. Jangan mengubah router atau menyambung ke jaringan sungguhan.

1. Router dan semua perangkat di rumah mendukung WPA3. Pilih antara Wi-Fi terbuka, WPA2 dengan AES, atau WPA3 Personal.
2. Keluarga ingin tamu bisa memakai internet tanpa mengelola router. Pilih antara jaringan tamu dan memberikan sandi admin.
3. Kamera rumah punya fitur pembaruan otomatis. Hanya dua anggota keluarga perlu melihat rekamannya. Tulis aturan untuk pembaruan dan akses rekaman.

**Jawab dulu:**

```text
10.4
1. Mode Wi-Fi: ... karena ...
2. Tamu mendapat ... karena ...
3. Pembaruan kamera: ... | Rekaman boleh dilihat oleh ... karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **WPA3 Personal.** Semua perangkat mendukungnya, jadi tidak ada perangkat lama yang membutuhkan mode transisi.
2. **Jaringan tamu.** Tamu hanya perlu internet. Sandi admin akan memberi wewenang mengubah pengaturan yang tidak mereka butuhkan.
3. **Gunakan pembaruan otomatis resmi** agar perbaikan keamanan terpasang. **Batasi penonton pada dua anggota keluarga** yang bertugas melihat rekaman demi menjaga privasi penghuni.

</details>

</details>

<details name="sesi-10">
<summary>Tahap 5 | Lab praktik: kelompokkan perangkat kafe</summary>

## 5. Lab praktik: Wi-Fi di kafe keluarga

**Analisis:** pelanggan hanya perlu internet. Kamera untuk pemilik. Periksa pembagian perangkat dalam [inventaris kafe rekaan](../bahan-lab/jaringan.csv). `Zona` menyatakan kelompok perangkat, `ModeWiFi` menyatakan perlindungan sambungannya.

**Praktik di Kali:** gunakan nama kolom di baris pertama untuk menentukan posisi `Alat` dan `ModeWiFi`. Buat dua tampilan dengan `grep` dan `cut`: alat tamu saja, lalu alat privat saja. Hitung setiap kelompok dan temukan mode kamera. Tidak perlu tersambung ke Wi-Fi atau mengubah router.

<details>
<summary>Petunjuk | Pilih kelompok dahulu, lalu kolom</summary>

```bash
head -n 1 jaringan.csv
grep ',Tamu,' jaringan.csv | cut -d, -f1,6
grep ',Privat,' jaringan.csv | cut -d, -f1,6
```

`grep` menyaring baris berdasarkan zona. `cut` menyisakan nama alat dan mode. Pastikan kedua perintah memakai zona berbeda.

</details>

**Kreasi:** buat kartu untuk pelanggan. Tuliskan cara meminta akses tamu dan apa yang dilakukan jika ada dua nama Wi-Fi yang sama. Jangan tulis sandi atau rincian perangkat privat.

**Bukti praktik:** `10.5 | Jumlah alat tamu/privat: ... | Zona dan mode kamera: ... | Kartu saya: ...`

Sebelum mengecek, tandai rancanganmu untuk memisahkan akses pelanggan dan pemilik: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** hasil pertama berisi satu tablet, hasil kedua tiga perangkat termasuk kamera berlabel `WPA2-AES`. Label privat di tabel belum membuktikan jaringan benar-benar terpisah. Pemilik tetap perlu mengatur pemisahan jaringan dan izin menonton rekaman.

**Praktik:** "Silakan konfirmasi jaringan tamu kepada staf di kasir. Jika dua jaringan masih tidak bisa dibedakan, gunakan data seluler atau tunda koneksi."

</details>

</details>

<details name="sesi-10">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apa yang sebenarnya dipisahkan?

Periksa rancangan awalmu. Bagian mana yang membantu pelanggan mengenali jaringan? Bagian mana yang membatasi akses ke kamera? Nilai apakah alasanmu tadi mencakup kedua kebutuhan.

**Jawab dulu:** `10.6 | Tadi saya ... | Dua hal yang saya bedakan atau campur: ... | Lain kali saya ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin mengganti nama Wi-Fi sudah cukup. Itu hanya membantu mengenali jaringan. Saya belum menjelaskan bahwa akses pelanggan perlu dipisahkan dari perangkat usaha."

</details>

</details>

<details name="sesi-10">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: pilih fokus sebelum minggu ketiga

Pilih satu bagian yang masih perlu dilatih: membedakan sandi, memisahkan akses, atau menulis petunjuk tamu. Tentukan satu hasil yang bisa kamu cek di kertas tanpa mengubah jaringan.

**Rencanaku:** `10.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sebelum sesi 11, saya akan membuat dua kolom akses untuk pemilik dan pelanggan. Kalau perhatian saya terpecah, saya tutup materi lain dan mulai dari siapa yang boleh melihat kamera."

</details>

</details>

Rujukan: [R17 - Apple, keamanan router Wi-Fi](https://support.apple.com/id-id/102766) | [NCSC Inggris, perlindungan perangkat](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online/protect-your-devices).

[Sebelumnya](./09-ip-dns-dan-router.md) | [Daftar sesi](../README.md) | [Lanjut ke 11: Cara kerja web](../minggu-3/11-web-dan-https.md)
