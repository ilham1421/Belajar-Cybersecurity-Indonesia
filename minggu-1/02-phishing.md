# 02. Pesan asli atau tipuan?

**Lab hari ini:** cocokkan permintaan pembayaran dengan arsip sekolah dan temukan bukti yang bisa kamu tunjukkan.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal di `bahan-lab`, editor teks dan [arsip pameran](../bahan-lab/pameran.txt).

<details open name="sesi-02">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: tamu di depan pintu

Seorang tamu memakai seragam sekolah dan mengaku disuruh guru mengambil buku. Nara mengenali seragamnya, tetapi belum pernah bertemu orang itu. Ia perlu memutuskan apakah buku boleh diserahkan.

## 2. Inti pengelabuan

- **Rekayasa sosial** memanfaatkan rasa percaya, takut, atau keinginan membantu untuk memengaruhi keputusan.
- **Phishing** adalah pengelabuan lewat pesan atau halaman yang menyamar sebagai pihak tepercaya.
- Perhatikan **tindakan yang diminta**: membaca jadwal, memasang lampiran, membayar, atau memberikan informasi.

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

Pesan yang benar tentang jadwal pun bisa disertai tautan yang tidak perlu kamu buka. Lampiran adalah berkas yang disertakan dalam pesan. Membuka lampiran dan membaca pemberitahuan adalah dua keputusan berbeda.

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

> Contoh jawaban: Diminta login. Saya tidak meminta perubahan akun, jadi saya akan memeriksa pemberitahuan di aplikasi sekolah tanpa memakai tautan pesan.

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

**Analisis:** akun dengan nama teman meminta Nara segera mentransfer biaya masuk pameran `PK-07` ke rekening baru. Tentukan dua hal yang perlu dicocokkan sebelum mempercayai tagihan.

**Praktik di Kali:** guru menyerahkan arsip kepada Nara sebelum pesan datang. Cari kode yang diklaim pengirim, lalu cocokkan nama dan biaya lewat arsip itu.

```bash
grep -n 'PK-07' pameran.txt
grep -n 'Kegiatan:' pameran.txt
grep -n 'Biaya:' pameran.txt
```

`grep` mencari teks di dalam berkas. `-n` memberi nomor baris agar kamu bisa menunjukkan letak bukti. Setelah baris pertama, berhenti sejenak. Apa yang masih belum terjawab?

Di editor teks Kali, tulis dua baris: `Klaim pesan: ...` dan `Keterangan arsip, baris ...: ...`. Jangan salin bagian khusus panitia.

**Kreasi:** susun satu kalimat untuk menunda transfer dan pilih jalur konfirmasi yang sudah dikenal. Tidak perlu menghubungi siapa pun.

**Bukti praktik:** `02.5 | Kode dan kegiatan: ... | Baris biaya dan isinya: ... | Keputusan: ... | Kalimat saya: ...`

Sebelum mengecek, tandai keputusanmu tentang transfer: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** kamu menemukan `PK-07` untuk Pameran Karya Kelas dan `Biaya: gratis` pada baris 8. Kode yang benar tidak membuat tagihannya benar. Jika kode tidak ditemukan, cek nama berkas dan tanda hubungnya. Jangan menyimpulkan biaya dari acara lain.

"Aku tunda dulu karena catatan panitia berbeda. Aku akan memastikan langsung ke guru." Kita punya alasan untuk menunda, tetapi belum tahu siapa yang mengirim pesan.

Latihan tambahan opsional: [R09 - Kuis phishing Google](https://phishingquiz.withgoogle.com/?hl=id). Pakai identitas rekaan.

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
