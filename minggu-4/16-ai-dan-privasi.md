# 16. AI, data pribadi, dan suara tiruan

**Lab hari ini:** bersihkan permintaan untuk kecerdasan buatan (AI) dari identitas rekaan dan periksa hasilnya tanpa mengirim apa pun.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [draf permintaan](../bahan-lab/draf/permintaan.txt). Pilih alat sendiri. Hasil akhir berupa draf baru di Home, bukan pesan ke layanan AI.

<details open name="sesi-16">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: minta bantuan menulis

Nara meminta teman merapikan satu kalimat di buku hariannya. Ia bisa menyalin kalimat itu ke secarik kertas. Temannya bisa membantu tanpa membaca halaman lain.

## 2. Inti AI dan privasi

- **AI** bisa menyusun kalimat dari instruksi dan bahan yang kamu kirim. Permintaan ini sering disebut *prompt*. Di sini artinya pesan kepada AI, berbeda dari tanda siap mengetik di terminal.
- **Data pribadi** bisa membantu mengenali seseorang, misalnya nama, foto wajah, atau nomor siswa.
- Setiap layanan punya aturan sendiri tentang cara menyimpan dan memakai masukan.
- AI juga bisa meniru wajah atau suara seseorang. Tiruan yang meyakinkan ini sering disebut **deepfake**.

**Pindai cepat:** cari istilah untuk tiruan wajah atau suara yang meyakinkan.

## 3. Temukan pola: hasil sama, bahan berbeda

Nara ingin menanyakan jam masuk besok kepada guru. Ia membandingkan dua cara meminta bantuan AI dalam contoh rekaan ini.

| Bahan yang diberikan | Hasil |
| --- | --- |
| A. Permintaan menulis pesan sopan beserta tangkapan layar grup berisi nama dan nomor teman | Draf pertanyaan yang sopan tentang jam masuk besok. |
| B. Permintaan menulis pesan sopan kepada guru tentang jam masuk besok | Draf pertanyaan yang sama jelasnya. |

Informasi apa yang bisa Nara buang tanpa mengurangi manfaat jawaban? Buat satu pertanyaan untuk memutuskan apakah suatu data perlu dikirim.

**Jawab dulu:** `16.3 | Saya pilih ... | Yang bisa dibuang: ... | Sebelum mengirim saya tanya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** deepfake.

Pilih B. AI perlu tahu tujuan, penerima secara umum, dan nada pesan. Nomor teman tidak membantu menyusun pertanyaan. Coba tanyakan, "Kalau bagian ini saya hapus, apakah tugasnya masih bisa selesai?"

Suara akrab belum memastikan identitas pengirim. Untuk permintaan uang, konfirmasi lewat kontak yang sudah kamu kenal sebelumnya.

<details>
<summary>Pendalaman opsional: data yang dikirim dan suara yang diterima</summary>

### Saat kamu yang mengirim informasi

Satu foto kartu pelajar bisa memuat nama, nomor siswa, wajah, dan nama sekolah sekaligus. Jika draf perlu menyebut nama, gunakan penanda `[nama]` lalu lengkapi sendiri setelah draf selesai. Jangan masukkan sandi atau kode verifikasi.

> Contoh permintaan: "Bantu tulis pesan sopan kepada guru untuk memastikan jam masuk kelas besok."

### Saat kamu yang menerima pesan

Mendengar suara yang akrab belum membuktikan siapa pengirimnya atau apakah permintaannya benar. Untuk permintaan uang atau data, periksa lewat jalur yang sudah kamu percaya sebelum pesan itu datang.

</details>

</details>

</details>

<details name="sesi-16">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: draf izin tidak masuk

Nara ingin membuat pesan izin tidak masuk kelas. Ia berencana melampirkan foto kartu pelajar, nomor telepon, alamat rumah, dan informasi bahwa ia tidak hadir hari Senin.

**Tanpa melihat catatan**, pilah data yang perlu dan tidak perlu. Susun satu kalimat permintaan kepada AI, bukan surat izin lengkap. Tunjukkan cara menyediakan tempat untuk nama tanpa menyebut nama asli. Cukup tulis di sini, tidak perlu mengirim apa pun ke layanan lain.

**Jawab dulu:**

```text
16.4
Perlu: ... | Tidak perlu: ...
Permintaan ke AI: "Bantu saya ..."
```

<details>
<summary>Cek jawaban tahap 4</summary>

Nara perlu menyampaikan kepada guru bahwa ia tidak hadir hari Senin. Foto kartu pelajar, nomor telepon, dan alamat rumah bisa dihilangkan tanpa mengubah maksud pesan.

> "Bantu saya menyusun pesan sopan kepada guru bahwa saya tidak bisa masuk kelas hari Senin, dengan `[nama]` sebagai pengganti nama saya."

Nara bisa mengisi namanya sendiri pada draf sebelum mengirim pesan kepada guru.

</details>

</details>

<details name="sesi-16">
<summary>Tahap 5 | Lab praktik: bersihkan draf secara lokal</summary>

## 5. Lab praktik: minta bantuan tanpa menyertakan identitas

**Analisis:** Nara menerima pesan suara dari nomor baru yang meminta uang. Alat pemeriksa menyebutnya "kemungkinan asli". Nara ingin bantuan merapikan kalimat penundaan. Sebelum menyunting, duga apakah permintaannya masih bisa dipahami jika semua nama dihilangkan.

**Praktik mandiri di Kali:** baca `draf/permintaan.txt`. Buat salinan yang masih menjelaskan situasi dan tujuan Nara, tetapi tidak menyebut nama, nomor siswa atau penanda kontak. Simpan, buka lagi, lalu periksa `Nara`, `SISWA-042`, `KONTAK-BIRU` dan `Dita`. Cek juga apakah nada dan maksud permintaan masih jelas.

<details>
<summary>Petunjuk jika buntu | Sunting salinan dan uji ulang</summary>

Boleh gunakan **Save As** di editor teks Kali dengan nama baru di Home. Jika memakai terminal, mulai dari `bahan-lab` dan baca draf dulu.

```bash
cat draf/permintaan.txt
```

**Artinya:** `cat` menampilkan seluruh isi `permintaan.txt` dari folder `draf` tanpa mengeditnya. Lanjutkan dengan perintah berikut hanya jika baris pertama memang berisi identitas saja.

```bash
lab=$(mktemp -d "$HOME/nara16-XXXXXX")
sed '1d;s/Dita/seorang teman/g' draf/permintaan.txt > "$lab/permintaan.txt"
cat "$lab/permintaan.txt"
grep -Eic 'Nara|SISWA-042|KONTAK-BIRU|Dita' "$lab/permintaan.txt"
```

**Arti tiap baris:**

1. `mktemp -d` membuat folder baru di `$HOME`. Enam `X` diganti karakter acak. `lab=$(...)` menyimpan alamatnya agar bisa dipakai lewat `$lab`.
2. `sed` mengolah teks draf. `1d` melewati baris pertama. Tanda `;` memisahkan dua instruksi. `s/Dita/seorang teman/g` mengganti setiap kemunculan `Dita` dengan `seorang teman` (`g` berarti semua kemunculan pada satu baris). `>` menyimpan hasil di folder baru tanpa mengubah draf asli.
3. `cat` kali ini membaca salinan dari `$lab`. Periksa apakah tujuan permintaan masih jelas.
4. `grep -Eic` mencari empat penanda di salinan. `-E` membuat `|` di dalam pola berarti "atau", `-i` mengabaikan perbedaan huruf besar dan kecil, dan `-c` menghitung baris yang cocok.

Hasil `0` berarti tidak ada kecocokan dengan empat penanda tadi. Informasi pribadi lain masih mungkin tertinggal. Baca lagi hasilnya.

</details>

**Kreasi:** tulis satu kalimat konfirmasi untuk jalur yang sudah dipercaya. Tentukan apa yang kamu tunda bila belum ada jawaban.

**Bukti praktik:** `16.5 | Identitas yang masih ditemukan: ... | Tujuan yang tersisa: ... | Cara konfirmasi: ... | Saya tunda ...`

Sebelum mengecek, tandai penilaianmu tentang permintaan uang: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika nama masih muncul, periksa apakah kamu membaca salinan di folder kerja atau draf asli di `draf`. Jika hasil pencarian `0` tetapi teksnya kosong, bandingkan dengan draf asli. Ambil kembali hanya kalimat yang menjelaskan situasi dan tujuan menulis.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** dari cara terminal:

```text
Ada pesan suara yang mengaku dari seorang teman dan meminta uang.
Bantu saya menulis jawaban sopan untuk menunda transfer sampai saya bisa memastikan permintaan ini.
0
```

**Cara membaca:** dua baris pertama adalah isi salinan. Angka `0` berasal dari pencarian empat penanda identitas. Jika kamu menyunting dengan editor, susunan kalimatmu boleh berbeda.

**Berhasil jika** keempat penanda hilang dan tujuan menunda transfer dengan sopan masih jelas. Hasil pemeriksa suara tidak membuktikan siapa pengirim permintaan saat ini.

**Praktik:** tunda transfer. Lewat jalur yang sudah dikenal, tanyakan, "Aku menerima permintaan uang dari nomor baru, apa benar kamu yang mengirimnya?"

</details>

**Tantangan mandiri:** di tab baru editor teks, ketik contoh rekaan `Balas lewat KONTAK-HIJAU.` Tekan **Ctrl+F** untuk mencari `KONTAK-BIRU`, lalu cari `KONTAK-` saja. Bandingkan hasilnya. Putuskan apa yang harus dibuang sebelum meminta bantuan menulis. Jangan kirim teks itu.

<details>
<summary>Cek tantangan mandiri</summary>

Pencarian pertama tidak menemukan apa pun. Pencarian kedua menemukan awalan `KONTAK-`. Daftar empat penanda lama bisa melewatkan kontak lain. Hilangkan kalimat tambahan itu karena cara menghubungi Nara tidak diperlukan untuk menyusun penundaan.

</details>

</details>

<details name="sesi-16">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apakah hasil alat mengubah pikiranmu?

Bayangkan pesan yang sama tanpa hasil pemeriksa suara. Apakah keputusanmu berbeda? Jelaskan mengapa kamu memberi bobot besar atau kecil pada kata "kemungkinan".

**Jawab dulu:** `16.6 | Tadi saya ... | Tanpa hasil alat saya ... | Yang masih perlu dipastikan: ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saat membaca 'kemungkinan asli', saya jadi lebih yakin. Padahal saya tetap belum tahu apakah teman saya meminta uang sekarang. Saya akan memisahkan penilaian rekaman dari konfirmasi permintaan."

</details>

</details>

<details name="sesi-16">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: siapkan respons saat terdesak

Pilih waktu untuk berlatih mengucapkan satu kalimat penundaan dan satu pertanyaan konfirmasi. Rencanakan apa yang kamu lakukan jika kontak tepercaya belum menjawab. Pakai cerita saja.

**Rencanaku:** `16.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sesudah makan siang, saya akan mengucapkan dua kalimat tanpa catatan. Jika dalam simulasi teman belum bisa dihubungi, saya latihan mengatakan bahwa saya akan menunggu sebelum mengambil keputusan."

</details>

</details>

Rujukan: [R25 - Kanada, privasi saat menggunakan AI](https://www.getcybersafe.gc.ca/en/blogs/why-you-should-never-give-your-personal-information-ai) | [R40 - OJK, penipuan menggunakan AI](https://www.ojk.go.id/id/berita-dan-kegiatan/info-terkini/Pages/Satgas-PASTI-Imbau-Masyarakat-Waspadai-Penipuan-Menggunakan-AI.aspx).

[Sebelumnya](../minggu-3/15-berbagi-di-cloud.md) | [Daftar sesi](../README.md) | [Lanjut ke 17: Gangguan layanan](./17-dos-dan-ddos.md)
