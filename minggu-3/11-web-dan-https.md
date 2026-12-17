# 11. Cara kerja web dan HTTPS

**Lab hari ini:** temukan awal percakapan TLS. Lalu periksa dua alamat toko yang sama-sama berhasil dibuka. Bedakan bukti tentang koneksi dari bukti tentang toko.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), [rekaman kelas](../bahan-lab/kelas.pcapng) dan [catatan web](../bahan-lab/web.csv). Pilih alat untuk masing-masing berkas sebelum membuka petunjuk.

<details open name="sesi-11">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: loket sekolah

Nara meminta jadwal di loket. Petugas bisa memberikan jadwal, menolak permintaan, atau mengatakan dokumen tidak ditemukan. Kalau Nara sama sekali tidak dapat menghubungi loket, ia belum menerima jawaban.

## 2. Inti komunikasi web

- **Browser** bertindak sebagai peminta (*client*). Ia mengirim permintaan atau *request*.
- **Server** mengirim balasan atau *response*. Balasan bisa memuat isi halaman dan kode status.
- **HTTP** mengatur pertukaran pesan itu. Kode status merangkum hasil satu permintaan.
- **HTTPS** memakai TLS untuk melindungi koneksi antara browser dan alamat yang dibuka.

**Pindai cepat:** temukan istilah Inggris untuk balasan dari server.

## 3. Temukan pola: tiga hasil dari portal

Nara mencatat apa yang terjadi saat membuka tiga halaman portal yang sama.

| Hasil yang terlihat | Kode dari server |
| --- | --- |
| Jadwal tampil | 200 |
| Halaman khusus guru menolak akun murid | 403 |
| Pengumuman lama tidak ditemukan | 404 |

Kemudian koneksi HP putus sebelum server menjawab. Apakah Nara boleh langsung mencatat 404? Simpulkan kapan ia punya cukup informasi untuk menuliskan kode status.

**Jawab dulu:** `11.3 | Boleh/tidak: ... | Petunjuk dari tabel: ... | Aturannya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** *response*.

Tidak. Pada ketiga baris ada balasan, termasuk saat halaman ditolak atau tidak ditemukan. Koneksi yang putus sebelum balasan tiba tidak memberi Nara kode status dari server. "Tidak tampil" saja belum berarti 404.

<details>
<summary>Pendalaman opsional: permintaan, kode status, dan HTTPS</summary>

Di sesi 09, HP Nara sudah menemukan alamat server sekolah. Sekarang Nara ingin **membuka jadwal**, bukan sekadar mengetahui alamatnya. Browser seperti Chrome bertindak sebagai **client**, pihak yang meminta. **Server** adalah pihak yang menjawab.

```text
Browser  -- permintaan (request): minta jadwal -->  Server
Browser  <-- balasan (response): isi dan status --  Server
```

**HTTP** adalah aturan percakapan itu. Dalam permintaan, browser menyatakan apa yang dibutuhkan. Balasan server memuat **kode status**, yaitu tiga angka yang memberi tahu hasil permintaan. Balasan juga bisa berisi jadwal atau penjelasan mengapa jadwal tidak bisa diberikan.

| Kode | Maksudnya dalam latihan ini | Respons yang masuk akal |
| --- | --- | --- |
| 200 OK | Permintaan berhasil. | Baca isi yang dikirim. |
| 403 Forbidden | Server memahami permintaan, tetapi menolak memberikannya. | Periksa apakah halaman itu memang untuk peranmu. |
| 404 Not Found | Server tidak menemukan halaman di alamat yang diminta. | Cari tautan terbaru dari halaman utama resmi. |

### Apa yang dilindungi HTTPS?

**HTTPS** melindungi koneksi dengan enkripsi, yaitu penyandian data selama dikirim. Browser juga memeriksa bukti identitas untuk nama situs yang dituju. Jika kamu memilih alamat yang keliru, sambungan ke alamat keliru itu pun bisa terlindungi. Periksa nama situs sebelum mengisi informasi pribadi.

**TLS** (*Transport Layer Security*) adalah aturan untuk menyiapkan dan melindungi percakapan itu. Di awal, browser menawarkan pilihan cara berkomunikasi dan server menjawab dengan pilihannya. Dua sapaan ini belum cukup untuk menyimpulkan semua pemeriksaan selesai atau halaman sudah tampil.

### Contoh dikerjakan

Nara membuka tautan album kelas tahun lalu. Server menjawab bahwa album sudah tidak ada di alamat tersebut.

1. Ada balasan, jadi kita tidak langsung menyimpulkan internet terputus.
2. Petunjuknya "tidak ada di alamat tersebut". Dalam pilihan latihan ini, kita pilih 404. Jika pesannya "khusus guru", petunjuknya menyangkut izin dan lebih cocok dengan 403.

> Contoh jawaban: 404, karena album tidak ditemukan di alamat lama. Saya akan mencari tautan album terbaru di portal resmi.

</details>

</details>

</details>

<details name="sesi-11">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: siapa menjawab apa?

**Tanpa melihat catatan**, ingat tiga kode status tadi. Hubungkan kode dengan hasil permintaan dan tindakan pengguna. Gunakan setiap kode sekali untuk contoh sederhana ini.

1. Formulir pendaftaran tampil dengan benar.
2. Alamat lama untuk poster lomba tidak lagi ditemukan.
3. Portal mengenali Nara sebagai murid dan menolak akses ke ruang penilaian guru.

Untuk kasus ketiga, lengkapi juga dua baris percakapan. Tanda `->` menunjukkan arah pesan. Cukup tulis siapa yang mengirim, siapa yang menerima, dan isi singkatnya.

**Jawab dulu:**

```text
11.4
1. Kode: ... | Petunjuk: ... | Tindakan: ...
2. Kode: ... | Petunjuk: ... | Tindakan: ...
3. Kode: ... | Petunjuk: ... | Tindakan: ...
Permintaan kasus 3: ... -> ... : minta ...
Balasan kasus 3:    ... -> ... : kode ... karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **200.** Formulir berhasil ditampilkan. Nara bisa membaca persyaratannya.
2. **404.** Poster tidak ditemukan di alamat lama. Cari tautan terbaru di halaman utama resmi.
3. **403.** Halamannya khusus guru dan Nara murid. Gunakan halaman murid. Jika memang ada kesalahan pemberian izin, hubungi pengelola.

```text
Permintaan: Browser Nara -> Server sekolah : minta halaman guru
Balasan:    Server sekolah -> Browser Nara : kode 403 karena akun murid
```

Nara berhasil dikenali sebagai murid. Penolakan terjadi saat server memeriksa izin, seperti pada sesi 05.

</details>

</details>

<details name="sesi-11">
<summary>Tahap 5 | Lab praktik: bedakan bukti TLS dan catatan toko</summary>

## 5. Lab praktik: dua toko, dua alamat

**Analisis:** pada bukti pembelian lama, toko keluarga Nara tercatat sebagai `seragam.example`. Ada penawaran seragam dari pesan baru. Cari bukti yang membedakan kedua alamat.

**Praktik di Kali:** gunakan dua sumber yang berbeda. Rekaman kelas **bukan** rekaman kedua toko. Tidak perlu membuka situs apa pun.

1. Lanjutkan rekaman sesi 09. Cari dua pesan setelah pembukaan koneksi TCP. Catat nama pesan dan arah pengirimannya. Tentukan apakah potongan ini cukup untuk menyatakan jadwal sudah tampil.
2. Di `web.csv`, temukan kedua baris `Toko`. Bandingkan jam, ejaan alamat, protokol dan kode. Cari juga satu layanan yang mendapat balasan `404`. Dari sumber mana kamu mengetahui kode tersebut?

<details>
<summary>Petunjuk | Buka rekaman dan pilih baris pada log</summary>

Di **Wireshark > File > Open**, buka `kelas.pcapng`. Urutkan menurut **No.** dan bandingkan **Source**, **Destination** serta **Info** pada dua baris terakhir. Klik masing-masing dan lihat bagian **Transport Layer Security** di rincian. Jangan memulai perekaman.

Di terminal dari `bahan-lab`, tampilkan judul dan pilih baris yang cocok. Tanda `$` di pola terakhir berarti akhir baris.

```bash
head -n 1 web.csv
grep ',Toko,' web.csv
grep ',404$' web.csv
```

</details>

**Kreasi:** tandai teks yang berbeda pada kedua nama situs. Tulis satu pesan kepada keluarga tentang cara mengecek penawaran tanpa menggunakan tautan baru.

**Bukti praktik:** `11.5 | Dua sapaan dan pengirim: ... | Batas bukti rekaman: ... | Jam yang cocok: ... | Beda ejaan: ... | Kode toko: ... | Layanan 404: ... | Pesan: ...`

Sebelum mengecek, tandai penilaianmu tentang keaslian toko: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** kamu menemukan `Client Hello` dari laptop pada baris 6 dan `Server Hello` dari server pada baris 7. Rekaman berhenti di awal perundingan TLS. Tidak ada balasan HTTP yang menunjukkan isi jadwal atau kode status.

Di `web.csv`, alamat yang dikenal muncul pukul 08.06. Pukul 08.07 ada tambahan `-kelas`. Keduanya tercatat menggunakan HTTPS dengan hasil 200. Catatan itu belum membuktikan kedua toko punya pemilik yang sama. Baris 404 adalah `PosterLama`.

**Praktik:** "Tunda pembayaran karena alamat tokonya berbeda. Kita lanjut hanya jika penawarannya bisa dipastikan lewat toko resmi."

</details>

</details>

<details name="sesi-11">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: tanda mana yang paling meyakinkanmu?

Pilih satu petunjuk yang paling memengaruhimu: kode 200, HTTPS, atau ejaan alamat. Apa yang benar-benar dibuktikan petunjuk itu? Periksa apakah kesimpulan awalmu melampaui bukti.

**Jawab dulu:** `11.6 | Tadi saya ... | Petunjuk: ... | Batas buktinya: ... | Sekarang saya ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin tokonya asli karena ada HTTPS. Saya menjawab pertanyaan tentang pemilik toko dengan bukti tentang koneksi. Lain kali saya periksa alamat toko secara terpisah."

</details>

</details>

<details name="sesi-11">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: latihan dua kolom

Pilih waktu untuk menulis apa yang terbukti dan belum terbukti dari satu tanda tadi. Buat cara agar perhatianmu tetap pada bukti meski cerita menyebut diskon besar.

**Rencanaku:** `11.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Malam ini saya akan mengisi dua kolom untuk HTTPS di kertas. Jika teralihkan oleh harga, saya tutup bagian penawaran dan baca ulang alamat dalam cerita."

</details>

</details>

Rujukan: [R18 - MDN, cara kerja web](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works) | [R51 - MDN, perlindungan oleh TLS](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security) | [R46 - Wireshark, membuka rekaman](https://www.wireshark.org/docs/wsug_html_chunked/ChIOOpenSection.html).

[Sebelumnya](../minggu-2/10-wifi-dan-iot.md) | [Daftar sesi](../README.md) | [Lanjut ke 12: Cookie dan sesi](./12-cookie-dan-sesi.md)
