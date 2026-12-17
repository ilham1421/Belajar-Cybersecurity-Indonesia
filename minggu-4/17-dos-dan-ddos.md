# 17. Situs tidak bisa dibuka: apa yang kita tahu?

**Lab hari ini:** saring catatan layanan untuk menemukan kapan gangguan terlihat dan bagian mana yang tetap berfungsi.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [catatan web rekaan](../bahan-lab/web.csv). Pilih alat sendiri. Semua bukti ada di berkas lokal.

<details open name="sesi-17">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: loket sekolah

Bayangkan loket sekolah tidak bisa melayani murid. Bisa jadi petugas sedang memperbaiki komputer, pengunjung sedang ramai, atau ada yang sengaja mengganggu layanan.

## 2. Inti gangguan layanan

- **Ketersediaan** berarti layanan bisa dipakai saat dibutuhkan.
- **Gejala** adalah masalah yang dialami pengguna, misalnya halaman tidak muncul.
- **DoS** (*Denial of Service*) adalah serangan yang bertujuan mengganggu ketersediaan layanan bagi pengguna yang berhak.
- **DDoS** (*Distributed Denial of Service*) adalah bentuk DoS yang berasal dari banyak sumber yang tersebar.

**Pindai cepat:** cari istilah untuk masalah yang langsung dirasakan pengguna.

## 3. Temukan pola: portal lambat saat pengumuman

Tepat ketika hasil ujian diumumkan, ribuan murid membuka portal. Nara dan teman-temannya mengeluh halaman lambat. Pengelola belum memberi penjelasan. Seorang murid menulis, "Banyak yang mengeluh, pasti DDoS."

Apa yang benar-benar diketahui? Beri satu penjelasan lain yang masuk akal. Simpulkan bukti apa yang masih dibutuhkan sebelum menyebut penyebab tertentu.

**Jawab dulu:** `17.3 | Fakta: ... | Kemungkinan lain: ... | Sebelum menyebut penyebab, saya perlu ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** gejala.

Nara dan teman-temannya mengalami halaman lambat. Banyak murid yang membuka hasil ujian bersamaan bisa membuat layanan kewalahan. Kata *distributed* menerangkan sumber serangan, bukan jumlah orang yang mengeluh. Dari keluhan saja kita belum tahu apakah ada serangan.

<details>
<summary>Pendalaman opsional: bedakan gejala, cakupan, dan konfirmasi</summary>

### Menilai informasi tanpa menebak

Pisahkan **gejala**, **cakupan**, dan **konfirmasi**. Gejala adalah apa yang dialami, misalnya jadwal tidak muncul. Cakupan berarti siapa atau layanan apa saja yang terdampak. Konfirmasi bisa berupa pemberitahuan resmi pengelola tentang penyebabnya.

Kalau informasi baru sebatas gejala, tulis "penyebab belum diketahui". Kamu tetap bisa menentukan langkah berikutnya, misalnya membaca pemberitahuan resmi atau meminta cara lain mengumpulkan tugas.

### Contoh dikerjakan

Nara bisa membaca jadwal dan pengumuman. Hanya halaman pengumpulan tugas yang tidak terbuka. Pengelola belum memberi kabar.

1. Catat gejalanya: halaman pengumpulan tugas tidak terbuka.
2. Batasi kesimpulan: dua halaman lain masih bisa dibuka. Belum ada bukti seluruh portal mati atau diserang.
3. Pilih langkah yang membantu Nara menyelesaikan tugas meskipun penyebabnya belum jelas.

> Contoh jawaban: Bagian pengumpulan tugas tidak bisa saya buka, tetapi jadwal masih terlihat. Penyebabnya belum diketahui. Saya akan memberi tahu guru dan menanyakan cara pengumpulan alternatif.

</details>

</details>

</details>

<details name="sesi-17">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: seberapa luas gangguannya?

**Tanpa melihat catatan**, hubungkan gejala, siapa yang terdampak, dan informasi resmi. Untuk setiap cerita, tulis satu fakta, kesimpulan yang didukung fakta itu, dan satu tindakan. Gunakan kata **mungkin** jika masih menduga.

| Cerita | Informasi yang tersedia |
| --- | --- |
| A | Semua situs tidak bisa dibuka di rumah Nara. Teman di tempat lain masih bisa masuk ke portal. |
| B | Hanya portal kelas yang tidak bisa dibuka. Pengelola mengumumkan perawatan pada jam itu. |
| C | Pengelola mengonfirmasi gangguan akibat DDoS dan menyediakan kanal sementara untuk mengumpulkan tugas. |

**Jawab dulu:**

```text
17.4
A. Fakta: ... | Kesimpulan: ... | Tindakan: ...
B. Fakta: ... | Kesimpulan: ... | Tindakan: ...
C. Fakta: ... | Kesimpulan: ... | Tindakan: ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

- **A.** Semua situs bermasalah di rumah, tetapi portal masih bisa diakses dari tempat lain. Mungkin ada gangguan koneksi rumah. Periksa pemberitahuan penyedia internet. Belum ada alasan menyatakan portal diserang.
- **B.** Gangguan terjadi pada jam perawatan resmi. Penjelasan yang paling sesuai adalah perawatan. Lihat perkiraan waktu selesai dan hubungi guru bila tenggat lebih awal.
- **C.** Pengelola mengonfirmasi DDoS. Nara boleh menyebut penyebab tersebut dengan merujuk pengumuman resmi. Gunakan cara pengumpulan sementara dari pengelola.

</details>

</details>

<details name="sesi-17">
<summary>Tahap 5 | Lab praktik: cari waktu gangguan</summary>

## 5. Lab praktik: tugas harus masuk sebelum pukul 12.00

**Analisis:** sekolah mengumumkan perawatan sampai 13.00. Tugas berisi data pribadi dan harus masuk pukul 12.00. Dari [catatan layanan rekaan](../bahan-lab/web.csv), cari bukti yang bisa kamu laporkan. Kode `503` berarti layanan sementara tidak dapat memenuhi permintaan.

**Praktik mandiri di Kali:** buat dua tampilan dari log. Satu menunjukkan perubahan hasil halaman `Tugas` sepanjang waktu. Satu lagi membandingkan semua layanan pada jam pertama gangguan terlihat. Catat kapan `503` pertama terlihat, kapan `200` terlihat lagi, dan bagian mana yang masih berfungsi. Jangan mengirim permintaan ke situs.

<details>
<summary>Petunjuk jika buntu | Bedakan penyaringan layanan dan waktu</summary>

Di terminal dari `bahan-lab`, cek urutan kolom. Pilih layanan dulu, lalu ambil jam dan kode.

```bash
head -n 1 web.csv
grep ',Tugas,' web.csv | cut -d, -f1,5
```

Setelah menemukan waktu pertama, cari semua layanan pada waktu itu. Contoh untuk pukul 11.50: `^` berarti awal baris dan `[.]` berarti titik.

```bash
grep '^11[.]50,' web.csv | cut -d, -f2,5
```

</details>

**Kreasi:** susun permintaan bantuan kepada guru. Usulkan satu jalur pribadi dan satu alternatif waktu, tanpa melampirkan tugas atau menebak penyebab.

**Bukti praktik:** `17.5 | Pertama 503: ... | Kembali terlihat 200: ... | Layanan lain saat 11.50: ... | Pesan: ...`

Sebelum mengecek, tandai pilihanmu tentang cara mengumpulkan tugas: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** Tugas menunjukkan `503` pukul 11.50 dan 11.52, kemudian `200` pukul 13.00. Jadwal masih memberi `200` pukul 11.50. Catatan ini tidak membuktikan DDoS, seluruh portal mati, atau gangguan berlangsung terus di antara dua pengamatan.

**Praktik:** "Bu, halaman pengumpulan belum bisa dibuka dan perawatan dijadwalkan sampai pukul 13.00. Karena batasnya pukul 12.00, bolehkah kami memakai jalur pribadi yang Ibu tunjuk atau mengumpulkan setelah portal pulih?"

</details>

</details>

<details name="sesi-17">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apa yang berubah karena tenggat?

Bayangkan batas pengumpulan masih besok. Apakah kamu akan memilih cara yang sama? Periksa apakah desakan waktu membuatmu mengabaikan satu fakta tentang tugas atau penerimanya.

**Jawab dulu:** `17.6 | Tadi saya ... | Tanpa desakan saya ... | Hal yang tetap perlu saya jaga: ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya sempat yakin mengirim ke grup adalah pilihan terbaik karena cepat. Kalau batasnya besok, saya pasti memeriksa penerimanya. Saya sadar tenggat tadi membuat saya melupakan data pribadi anggota."

</details>

</details>

<details name="sesi-17">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: buat batas waktu untuk beralih rencana

Gunakan tenggat pukul 12.00 dalam cerita. Tentukan kapan kamu akan memeriksa pengumuman dan kapan beralih ke permintaan bantuan. Nyatakan apa yang kamu lakukan jika guru belum menjawab.

**Rencanaku:** `17.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Saat mengulang simulasi besok, saya akan menandai 11.50 untuk membaca pengumuman dan 11.51 untuk meminta petunjuk guru. Jika belum ada balasan, saya catat waktu kendala dan simpan tugas tanpa mengirimnya ke grup."

</details>

</details>

Rujukan: [R39 - BSSN, panduan nomor 4 sampai 6](https://www.bssn.go.id/panduan-keamanan/) | [R36 - ENISA, ringkasan ancaman 2026](https://www.enisa.europa.eu/news/exploring-the-evolution-of-the-cyber-threat-landscape-how-dependencies-weaken-our-digital-resilience).

[Sebelumnya](./16-ai-dan-privasi.md) | [Daftar sesi](../README.md) | [Lanjut ke 18: Catatan aktivitas](./18-catatan-aktivitas.md)
