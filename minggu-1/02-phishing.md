# 02. Pesan asli atau tipuan?

**Lab hari ini:** cocokkan permintaan pembayaran dengan arsip sekolah (catatan yang sudah disimpan) dan temukan bukti yang bisa kamu tunjukkan.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal di `bahan-lab`, editor teks dan [arsip pameran](../bahan-lab/pameran.txt).

<details open name="sesi-02">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: tamu di depan pintu

Seorang tamu memakai seragam sekolah dan mengaku disuruh guru mengambil buku. Nara mengenali seragamnya, tetapi belum pernah bertemu orang itu. Ia perlu memutuskan apakah buku boleh diserahkan.

## 2. Inti pengelabuan

- **Rekayasa sosial** memanfaatkan rasa percaya, takut, atau keinginan membantu untuk memengaruhi keputusan.
- **Phishing** adalah pengelabuan lewat pesan atau halaman yang menyamar sebagai pihak tepercaya.
- Perhatikan **tindakan yang diminta**: membaca jadwal, membuka lampiran (berkas yang ikut dikirim), membayar, atau memberikan informasi.

**Pindai cepat:** temukan istilah untuk pesan yang menyamar sebagai pihak tepercaya.

## 3. Temukan pola: siapa yang membenarkan kabar?

Sebuah pesan mengumumkan perubahan jadwal. Nara membalas pesan itu dan pengirim menjawab "benar". Dita membuka sendiri aplikasi sekolah yang biasa ia pakai dan melihat jadwal baru yang sama.

Keduanya mendapat jawaban yang cocok. Konfirmasi siapa yang memberi bukti tambahan lebih kuat? Simpulkan satu aturan untuk memeriksa kabar berikutnya.

**Jawab dulu:** `02.3 | Saya pilih ... karena ... | Saat mengecek kabar, saya akan ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** phishing.

Dita punya bukti dari **jalur lain yang sudah dipercaya**. Nara baru mendengar pengirim membenarkan pesannya sendiri. Saat memeriksa permintaan, cari sumber yang tidak bergantung pada pengirim tadi.

<details>
<summary>Pendalaman opsional: cara memeriksa pesan dan lampiran</summary>

Pesan yang benar tentang jadwal pun bisa disertai tautan, yaitu alamat yang bisa diklik. Membaca pemberitahuan tidak mengharuskanmu membuka tautan atau lampirannya.

### Cara menilai pesan

| Yang diperiksa | Cara menilainya |
| --- | --- |
| Permintaan | Sebutkan tindakan yang diinginkan pengirim, misalnya membayar, memasang aplikasi, atau sekadar membaca pengumuman. |
| Kecocokan | Bandingkan dengan hal yang kamu tahu. Apakah kamu sedang menunggu paket atau memang punya janji membayar? |
| Konfirmasi | Buka aplikasi resmi dari ikon yang biasa kamu pakai atau hubungi kontak lama. Jangan mengandalkan nomor atau tautan yang baru diberikan pengirim. |

Pesan yang mendesak bisa saja benar. Desakan adalah alasan untuk berhenti sejenak. Nama, foto, dan logo yang tampak meyakinkan juga belum cukup untuk membuktikan siapa pengirimnya.

### Contoh dikerjakan

Ada pesan yang mengaku dari sekolah dan meminta Nara segera masuk lewat tautan untuk memeriksa perubahan akun.

1. Yang diminta adalah **masuk ke akun**. Jika salah tempat, informasi pribadi Nara bisa tersebar.
2. Nara tidak meminta perubahan akun. Ada alasan untuk memeriksa, tetapi belum cukup bukti untuk menyimpulkan pesannya palsu.
3. Nara membuka aplikasi sekolah dari ikon di HP dan memeriksa pemberitahuan di sana. Jika masih ragu, ia bisa menghubungi sekolah lewat kontak yang sudah dikenal.

> Contoh jawaban: Saya diminta masuk ke akun (*login*). Saya tidak meminta perubahan akun, jadi saya akan memeriksa pemberitahuan di aplikasi sekolah tanpa memakai tautan pesan.

</details>

</details>

</details>

<details name="sesi-02">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: periksa dua kabar

**Tanpa melihat catatan**, hubungkan permintaan, petunjuk yang kamu punya, dan jalur pengecekan. Jangan membuka tautan atau lampiran sungguhan.

| Kabar | Situasi |
| --- | --- |
| A | Pesan paket meminta Nara memasang aplikasi dari lampiran. Nara tidak sedang menunggu paket. |
| B | Pesan mengatakan tugas Nara belum masuk dan memintanya mengirim ulang berkas. Ia masih punya tanda terima dari portal kelas. |

**Jawab dulu:**

```text
02.4
A. Isi: ... | Petunjuk: ... | Langkah aman: ...
B. Isi: ... | Petunjuk: ... | Langkah aman: ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

- **A.** Diminta memasang aplikasi. Nara tidak menunggu paket dan pemasangan itu tidak diharapkan. Jangan buka lampiran. Periksa daftar pesanan di aplikasi belanja jika perlu.
- **B.** Diminta mengirim ulang berkas, padahal ada tanda terima. Cek status di portal yang biasa dipakai atau tanya guru melalui kontak sekolah. Perbedaan informasi perlu diperiksa, belum membuktikan penipuan.

</details>

</details>

<details name="sesi-02">
<summary>Tahap 5 | Lab praktik: cek tagihan pameran</summary>

## 5. Lab praktik: teman minta transfer

**Analisis:** akun dengan nama teman meminta Nara segera mentransfer biaya masuk pameran `PK-07` ke rekening baru. Kalau tagihan itu benar, keterangan apa yang kamu harapkan ada di arsip? Tentukan dua hal yang akan kamu cocokkan.

**Praktik di Kali:** guru menyerahkan arsip kepada Nara sebelum pesan datang. Cari kode yang diklaim pengirim, lalu cocokkan nama dan biaya lewat arsip itu.

```bash
grep -n 'PK-07' pameran.txt
grep -n 'Kegiatan:' pameran.txt
grep -n 'Biaya:' pameran.txt
```

**Arti tiap baris:**

1. `grep` menampilkan baris di `pameran.txt` yang memuat teks `'PK-07'`. `-n` menambahkan nomor baris di depan hasil. Berhenti sejenak. Apa yang masih belum terjawab?
2. `grep -n 'Kegiatan:'` mencari nama kegiatan di arsip yang sama. Tanda `:` ikut dicari. Cocokkan nama kegiatan dengan pesan.
3. `grep -n 'Biaya:'` mencari keterangan biaya. Angka sebelum tanda `:` pertama adalah nomor baris di arsip, bukan jumlah uang.

Ketiga perintah hanya membaca arsip. Berbeda dengan `head -n 1`, `-n` pada `grep` tidak membatasi jumlah baris.

<details>
<summary>Pertama kali memakai editor teks di Kali</summary>

Editor teks adalah buku catatan untuk mengetik dan menyimpan tulisan. Teks di sini tidak dijalankan sebagai perintah.

1. Buka menu aplikasi Kali. Cari **Mousepad** atau **Text Editor**. Jika namanya berbeda, pakai editor teks yang tersedia.
2. Pilih **File > New**. Tab di atas menunjukkan dokumen aktif, area kosong di bawahnya tempat menulis. Pastikan yang aktif dokumen baru, bukan `pameran.txt`.
3. Setelah menulis, tekan **Ctrl+S**, pilih Home dan beri nama baru, misalnya `catatan-pameran.txt`. Jika nama sudah dipakai, pilih nama lain. Buka lagi lewat **File > Open** untuk memastikan kedua baris tersimpan.

</details>

Di editor teks Kali, tulis dua baris: `Klaim pesan: ...` dan `Keterangan arsip, baris ...: ...`. Klaim adalah hal yang dikatakan pengirim dan masih perlu diperiksa. Jangan salin bagian khusus panitia.

**Kreasi:** susun satu kalimat untuk menunda transfer dan pilih jalur konfirmasi yang sudah dikenal. Tidak perlu menghubungi siapa pun.

**Bukti praktik:** `02.5 | Kode dan kegiatan: ... | Baris biaya dan isinya: ... | Keputusan: ... | Kalimat saya: ...`

Sebelum mengecek, tandai keputusanmu tentang transfer: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika tidak ada baris yang tampil, periksa apakah kamu mengetik angka nol di `PK-07`, bukan huruf O. `grep` biasanya membedakan huruf besar dan kecil. Jika teks muncul tanpa nomor, periksa opsi `-n`. Hasil kosong saja belum membuktikan tagihan palsu.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** dari tiga pencarian sesuai urutan perintah:

```text
5:Kode kegiatan: PK-07
4:Kegiatan: Pameran Karya Kelas
8:Biaya: gratis
```

**Cara membaca:** `5`, `4`, dan `8` menunjukkan posisi dalam arsip. Baris 5 muncul dulu karena kode dicari lebih dulu. Kode kegiatannya cocok, tetapi keterangan biaya bertentangan dengan tagihan.

**Berhasil jika** kamu bisa menunjuk bukti tentang kegiatan dan biaya, lalu memilih cara konfirmasi yang tidak bergantung pada pesan baru.

"Aku tunda dulu karena catatan panitia berbeda. Aku akan memastikan langsung ke guru." Kita punya alasan untuk menunda, tetapi belum tahu siapa yang mengirim pesan.

Latihan tambahan opsional: [R09 - Kuis phishing Google](https://phishingquiz.withgoogle.com/?hl=id). Pakai identitas rekaan.

</details>

**Tantangan mandiri:** pesan baru menyebut pameran pindah ke aula pukul 09.00. Gunakan pencarian bernomor yang sama untuk `Waktu:` dan `Tempat:`. Tulis dua bukti dan satu langkah untuk memastikan apakah jadwal memang berubah.

<details>
<summary>Cek tantangan mandiri</summary>

Ganti teks di dalam petik pada `grep -n` untuk mencari masing-masing keterangan. Arsip menampilkan `6:Waktu: Jumat pukul 10.00` dan `7:Tempat: Perpustakaan`. Arsip dan pesan berbeda. Karena perubahan masih mungkin terjadi, cek pengumuman terbaru melalui kanal resmi sekolah yang sudah dikenal.

</details>

</details>

<details name="sesi-02">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apa yang membuatmu percaya?

Ingat alasan pertamamu saat melihat nama teman dan permintaan mendesak. Mana yang paling memengaruhi keputusanmu? Periksa apakah alasan itu cukup untuk memastikan siapa pengirimnya.

**Jawab dulu:** `02.6 | Tadi saya ... | Yang paling memengaruhi saya: ... | Setelah mengecek, saya ... karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya ragu menunda karena kasihan pada teman. Setelah membaca lagi, saya sadar rasa kasihan tidak membuktikan siapa yang meminta uang. Saya tetap menunggu konfirmasi."

</details>

</details>

<details name="sesi-02">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: latih jeda sebelum menjawab

Jadwalkan satu latihan dengan pesan rekaan. Siapkan kalimat untuk menunda keputusan dan satu cara memeriksa kabar. Tentukan apa yang kamu lakukan jika merasa harus cepat membalas.

**Rencanaku:** `02.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sebelum belajar besok, saya akan berlatih mengucapkan satu kalimat penundaan dan menyebut satu kontak tepercaya. Kalau terasa mendesak, saya berhenti sejenak dan membaca lagi apa yang diminta."

</details>

</details>

Rujukan: [R10 - Get Cyber Safe, Kanada](https://www.getcybersafe.gc.ca/en/cyber-security-awareness-month).

[Sebelumnya](./01-risiko-dan-cia.md) | [Daftar sesi](../README.md) | [Lanjut ke 03: Sandi unik](./03-sandi-unik.md)
