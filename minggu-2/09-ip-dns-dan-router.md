# 09. IP, DNS, dan router

**Lab hari ini:** ikuti perjalanan satu permintaan dari laptop Nara. Bedakan alamat DNS dari alamat tujuan dan temukan dua cara pengiriman data.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal, Wireshark, [inventaris jaringan](../bahan-lab/jaringan.csv) dan [rekaman kelas.pcapng](../bahan-lab/kelas.pcapng). Semua paket dibuat untuk latihan.

<details open name="sesi-09">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: menelepon guru

Nara memilih "Guru Kelas" di daftar kontak. HP menemukan nomornya, lalu panggilan tersambung dan guru menjawab. Daftar kontak membantu mencari nomor, tetapi gurulah yang menjawab.

## 2. Inti perjalanan data

- **Domain** adalah nama situs. **Alamat IP** adalah alamat yang dipakai jaringan untuk mengirim data.
- **DNS** membantu menemukan alamat IP berdasarkan nama domain.
- **Wi-Fi** menghubungkan HP ke jaringan di sekitar. **Router** meneruskan data antarjaringan.
- **Browser** meminta halaman, lalu **server** tujuan mengirim balasan.

**Pindai cepat:** cari perangkat yang meneruskan data antarjaringan.

## 3. Temukan pola: sinyal penuh, hasil berbeda

Di rumah Nara, HP tetap menampilkan sinyal Wi-Fi penuh. HP bisa mengirim dokumen ke printer lokal, tetapi tidak bisa membuka situs apa pun. Ketika memakai data seluler, portal sekolah terbuka.

Bagian koneksi mana yang terbukti berfungsi? Simpulkan apa yang bisa dan tidak bisa kamu ketahui hanya dari ikon Wi-Fi.

**Jawab dulu:** `09.3 | Bukti: ... | Ikon menunjukkan ... tetapi belum menjamin ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** router.

Nara bisa menjangkau printer, jadi setidaknya koneksi lokal itu berfungsi. Ikon Wi-Fi menunjukkan kekuatan sinyal ke pemancar terdekat. Sambungan dari rumah ke internet masih bisa terganggu. Portal yang terbuka lewat data seluler belum memberitahukan penyebab pasti masalah di rumah.

<details>
<summary>Pendalaman opsional: jalur permintaan dari HP ke server</summary>

| Istilah | Peran dalam cerita |
| --- | --- |
| Domain | Nama tujuan yang mudah diingat, seperti `kelas.example`. Ini nama rekaan untuk latihan. |
| Alamat IP (*Internet Protocol*) | Alamat yang dipakai jaringan untuk mengirim data, misalnya `192.0.2.10` dalam ilustrasi. |
| DNS (*Domain Name System*) | Layanan pencarian yang membantu menemukan alamat IP berdasarkan nama domain. |
| Router | Alat yang meneruskan data antarjaringan. Router rumah membantu data dari HP menuju internet dan sebaliknya. |
| Server | Komputer atau layanan yang menerima permintaan dan memberikan jawaban, misalnya isi jadwal. |

**Wi-Fi** menghubungkan HP ke jaringan di dekatnya tanpa kabel. **Internet** menghubungkan banyak jaringan. Di rumah Nara, alat yang memancarkan Wi-Fi juga berfungsi sebagai router. HP bisa tetap terhubung ke alat itu meski sambungan internet rumah terputus.

### Contoh dikerjakan

Bayangkan Nara ingin menelepon guru. Kontaknya tersimpan dengan nama "Guru Kelas".

1. Nara memilih nama. HP mencari nomor yang cocok di daftar kontak.
2. Telepon memakai nomor itu untuk menghubungi guru. Guru yang menjawab, bukan daftar kontak.
3. Cocokkan peran: nama kontak mirip domain, nomor mirip alamat IP, dan pencarian kontak mirip DNS.

> Contoh jawaban: Daftar kontak membantu menemukan tujuan. Setelah nomor diketahui, Nara bisa menelepon guru. Begitu pula DNS membantu menemukan alamat, sedangkan isi jadwal berasal dari server.

Perangkat bisa menyimpan hasil pencarian untuk sementara. Jika alamat belum tersimpan, perangkat bisa meminta bantuan DNS untuk menemukannya.

### Apa yang akan terlihat di Wireshark?

**Paket** adalah satu kiriman data. **Protokol** adalah aturan yang dipakai untuk bertukar data. Satu kiriman bisa mengikuti beberapa aturan sekaligus. Bayangkan surat yang punya isi, amplop dan cara pengiriman.

- [R49 - UDP](https://developer.mozilla.org/en-US/docs/Glossary/UDP) mengirim pesan tanpa membuka koneksi lebih dahulu. UDP sendiri tidak menjamin pesan tiba atau urut.
- [R50 - TCP](https://developer.mozilla.org/en-US/docs/Glossary/TCP) membangun koneksi lalu mengatur pengiriman data secara berurutan. Tiga pesan pembukanya di latihan ini bisa dibaca sebagai "mulai", "siap", lalu "diterima".

Di rekaman ini DNS memakai UDP. DNS juga bisa memakai cara pengiriman lain. Jangan menjadikan satu contoh sebagai aturan untuk semua jaringan.

</details>

</details>

</details>

<details name="sesi-09">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: susun perjalanan jadwal

**Tanpa melihat catatan**, ingat peran DNS, router, dan server. Anggap alamat IP portal belum tersimpan dan koneksi sudah berfungsi. Gunakan empat kartu berikut tanpa membuka situs sungguhan.

| Kartu | Kejadian |
| --- | --- |
| A | Server mengirim jadwal sebagai balasan. |
| B | Nara mengetik nama portal kelas. |
| C | Browser mengirim permintaan jadwal ke alamat tujuan. |
| D | Perangkat mencari alamat IP untuk nama portal. |

1. Urutkan huruf dari kejadian paling awal sampai paling akhir.
2. Lengkapi gambar jalur pengiriman permintaan dengan kata **router** dan **server**, masing-masing sekali.
3. Tulis kegunaan DNS dan jelaskan mengapa DNS tidak perlu menjadi kotak di tengah jalur pengiriman jadwal.

**Jawab dulu:**

```text
09.4
1. Urutan: ... > ... > ... > ...
2. HP Nara -- Wi-Fi -- [ ... ] -- Internet -- [ ... ] portal kelas
3. DNS diperlukan saat ... untuk ... Isi jadwal dikirim oleh ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **B > D > C > A.** Nama portal memberi petunjuk untuk mencari IP. Setelah alamat ditemukan, browser bisa meminta jadwal. Server baru membalas setelah menerima permintaan.
2. **HP Nara > Wi-Fi > router > Internet > server portal kelas.** Router meneruskan data ke jaringan lain. Server tujuan yang menyediakan jadwal.
3. **DNS** membantu saat perangkat mengetahui nama tetapi perlu mencari alamat IP. Pengiriman isi jadwal adalah percakapan browser dengan server tujuan. DNS tidak perlu meneruskan isi jadwal.

Kalau kamu menaruh DNS sebagai pengirim jadwal, coba kembali ke contoh telepon: yang menjawab panggilan adalah guru.

</details>

</details>

<details name="sesi-09">
<summary>Tahap 5 | Lab praktik: baca rekaman DNS dan awal koneksi di Wireshark</summary>

## 5. Lab praktik: siapa yang menjawab dan siapa yang dituju?

**Analisis:** laptop Nara ingin membuka `kelas.example`. Prediksi apakah alamat mesin yang menjawab pertanyaan DNS selalu sama dengan alamat portal. `Gerbang` di tabel adalah alamat router yang dipakai untuk menuju jaringan lain.

**Praktik di Kali:** Wireshark di sini seperti pemutar ulang perjalanan data. Gunakan hanya berkas yang disediakan. Tidak perlu memilih antarmuka, memulai perekaman, atau membuka situs.

1. Di `bahan-lab`, cari baris `Laptop` dan `HP` menggunakan `grep`. Catat kolom yang berbeda dan fungsi dua alamat yang sama.
2. Cari **Wireshark** di menu Kali. Pilih **File > Open** dan buka `kelas.pcapng` dari folder bahan. Pastikan ada **7 baris**. Jika aplikasi belum ada, kirim `09.5 | Wireshark belum ada`. Tidak perlu memasangnya juga di Windows.
3. Pada dua baris DNS, cocokkan **Source** (pengirim) dan **Destination** (tujuan) dengan tabel. Baca alamat jawaban di kolom **Info** pada baris balasan. Bandingkan dengan tujuan baris berikutnya.
4. Klik baris pertama dan ketiga secara bergantian. Di panel rincian, temukan nama aturan pengiriman di bawah IP. Mana yang langsung membawa pertanyaan? Mana yang mengawali koneksi dengan tiga pesan? Simpan dua baris terakhir untuk sesi 11.

<details>
<summary>Petunjuk | Membaca dua kolom alamat dan lapisan pengiriman</summary>

```bash
head -n 1 jaringan.csv
grep '^Laptop,' jaringan.csv
grep '^HP,' jaringan.csv
```

Urutkan tabel Wireshark berdasarkan **No.** dari kecil ke besar dan kosongkan penyaring tampilan. Setiap baris adalah satu paket. `query` berarti pertanyaan, `response` berarti jawaban. Jika kolom terpotong, buka rincian **Domain Name System > Answers** di baris balasan.

Kolom **Protocol** bisa menampilkan nama isi pesan. Di rincian, cari **User Datagram Protocol** (UDP, tanpa pembukaan koneksi) atau **Transmission Control Protocol** (TCP, membuka koneksi dan mengurutkan data).

</details>

**Kreasi:** gambar dua panah terpisah dari laptop: satu ke penjawab DNS, satu ke portal. Beri label peran dan cara pengiriman di setiap panah.

**Bukti praktik:** `09.5 | IP laptop rekaan: ... | Gerbang: ... | DNS: ... | Alamat jawaban: ... | Cara pengiriman baris 1 dan 3: ... | Yang belum terbukti: ...`

Sebelum mengecek, tandai kesimpulanmu tentang server sekolah: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** kamu bisa menunjuk bukti berikut dari tabel dan rekaman.

- Laptop `192.0.2.12` dan HP `192.0.2.10` berbeda IP, tetapi gerbang `192.0.2.1` dan DNS `203.0.113.7` sama.
- Baris 1-2: laptop bertanya dan DNS menjawab lewat UDP. Di balasan, `203.0.113.7` adalah pengirim. Alamat **di dalam jawaban** untuk `kelas.example` adalah `203.0.113.80`.
- Baris 3-5: laptop mulai terhubung ke `203.0.113.80` lewat TCP. Tiga pesan pembukanya ditandai `SYN`, `SYN, ACK`, lalu `ACK`. Kita belum melihat isi jadwal atau bukti halaman berhasil tampil.

</details>

</details>

<details name="sesi-09">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: seberapa jauh buktimu berlaku?

Saat membaca balasan DNS, apakah kamu memakai alamat pengirim atau alamat yang tertulis di dalam jawaban? Baris mana yang membuatmu mengoreksi atau mempertahankan pilihan itu?

**Jawab dulu:** `09.6 | Tadi saya ... | Petunjuk utama: ... | Tanpa petunjuk itu saya ... karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya sempat yakin alamat pengirim balasan adalah alamat portal. Tujuan baris berikutnya berbeda. Saya kembali membaca isi jawaban DNS dan menemukan alamat yang cocok."

</details>

</details>

<details name="sesi-09">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: gambar sedikit demi sedikit

Pilih waktu dan tempat untuk menggambar perjalanan permintaan halaman tanpa catatan. Tentukan bagian yang ingin kamu ingat dan langkah kecil jika lupa satu istilah.

**Rencanaku:** `09.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Setelah sarapan, saya akan menggambar HP, router, dan server di buku lalu menandai fungsi DNS. Jika lupa satu nama, saya tulis dulu fungsinya dan baru cek istilahnya."

</details>

</details>

Rujukan: [R16 - Microsoft Learn, dasar jaringan](https://learn.microsoft.com/id-id/training/modules/network-fundamentals/) | Wireshark: [R46 - membuka berkas](https://www.wireshark.org/docs/wsug_html_chunked/ChIOOpenSection.html), [R47 - daftar paket](https://www.wireshark.org/docs/wsug_html_chunked/ChUsePacketListPaneSection.html), [R48 - rincian paket](https://www.wireshark.org/docs/wsug_html_chunked/ChUsePacketDetailsPaneSection.html).

[Sebelumnya](./08-izin-aplikasi.md) | [Daftar sesi](../README.md) | [Lanjut ke 10: Wi-Fi dan perangkat pintar](./10-wifi-dan-iot.md)
