# 14. Enkripsi dan hash

**Lab hari ini:** ubah satu angka di salinan jadwal, pulihkan, lalu bandingkan tiga hasil dengan satu acuan SHA-256.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [jadwal resmi rekaan](../bahan-lab/resmi/jadwal.txt). Pilih cara mengecek keutuhan tanpa mengubah sumber.

<details open name="sesi-14">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: kotak kiriman

Nara mengirim catatan dalam kotak berkunci. Penerima juga mendapat tanda pembanding dari Nara untuk memeriksa isi kiriman. Membuka kunci dan memeriksa tanda menjawab dua pertanyaan yang berbeda.

## 2. Inti enkripsi dan hash

- **Enkripsi** menyandikan isi dengan kunci agar tidak mudah dibaca pihak lain.
- **Dekripsi** mengembalikan isi yang tersandi menggunakan kunci yang sesuai.
- **Hash** adalah tanda ringkas hasil perhitungan atas isi berkas. Untuk membandingkan dua berkas, gunakan cara hitung yang sama.

**Pindai cepat:** cari istilah untuk mengembalikan pesan tersandi agar bisa dibaca.

## 3. Temukan pola: nama sama atau isi sama?

Guru mengumumkan tanda pembanding melalui portal resmi. Kode di tabel hanya simbol rekaan, bukan hash sungguhan.

| Salinan | Nama | Tanda isi |
| --- | --- | --- |
| Acuan guru | `modul.pdf` | KUNING-27 |
| A | `materi-kelas.pdf` | KUNING-27 |
| B | `modul.pdf` | HIJAU-83 |

Salinan mana yang lebih kuat buktinya memiliki isi yang sama dengan acuan? Dari dua baris itu, simpulkan apa yang lebih berguna untuk membandingkan isi dan apa yang belum terbukti.

**Jawab dulu:** `14.3 | Pilihan: ... | Bukti: ... | Aturan: ... | Belum terbukti: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** dekripsi.

Pilih A. Tanda isinya cocok dengan acuan tepercaya meskipun namanya berbeda. B punya nama yang sama, tetapi tandanya berbeda. Kita belum tahu mengapa B berbeda. Bisa jadi versinya lebih lama atau unduhannya tidak lengkap.

Perbandingan hash yang andal memberi bukti kuat tentang kesamaan isi dengan acuan. Itu tidak otomatis menjamin isi berkas aman. Bedakan **keutuhan** dari **kerahasiaan** berikut.

<details>
<summary>Pendalaman opsional: beda enkripsi dan hash</summary>

### Enkripsi: siapa yang bisa membaca?

Komputer mengolah pesan menggunakan kunci sehingga hasilnya tersandi. Pihak dengan kunci yang sesuai bisa membaca isinya kembali.

```text
Pesan asli -> enkripsi -> pesan tersandi -> dekripsi -> pesan asli
```

Jika semua orang juga diberi kunci untuk membacanya, tujuan merahasiakan pesan tidak tercapai. Jadi pengaturan siapa yang berhak memakai kuncinya juga penting.

### Hash: apakah isinya cocok?

Dengan cara hitung yang sama, isi yang sama memberikan hasil hash yang sama. Perubahan kecil pada isi biasanya menghasilkan tanda yang berbeda.

```text
Guru:   isi modul resmi -> hitung hash -> tanda acuan
Nara:   isi unduhan     -> hitung hash -> tanda salinan
                                         bandingkan keduanya
```

Hash tidak dirancang untuk mengembalikan isi aslinya. Untuk memeriksa unduhan, Nara perlu tanda acuan dari sumber tepercaya dan cara hitung yang sama. Nama berkas yang sama saja belum cukup.

### Contoh dikerjakan

Guru mengumumkan tanda `BIRU-12`. Tanda milik Nara `BIRU-21`. Ini simbol latihan yang disederhanakan.

1. Bandingkan seluruh tanda, termasuk angka terakhir. Warnanya sama, tetapi urutan angkanya berbeda.
2. Dalam contoh ini, perbedaan menunjukkan isi tidak cocok. Hasil itu belum memberi tahu penyebabnya.

> Contoh jawaban: Salinan belum cocok karena 12 berbeda dari 21. Saya akan memastikan saya membandingkan versi modul yang sama dengan acuan guru.

</details>

</details>

</details>

<details name="sesi-14">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: lindungi dan periksa

**Tanpa melihat catatan**, pilih konsep yang cocok untuk tiga pekerjaan. Nara ingin merahasiakan pesan selama dikirim, penerima ingin membacanya kembali, lalu memeriksa apakah dokumen yang sudah dibuka cocok dengan versi asli guru.

**Jawab dulu:**

```text
14.4
1. Merahasiakan: ... karena ...
2. Membaca kembali: ... memerlukan ...
3. Mencocokkan isi: ... dibandingkan dengan ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **Enkripsi** menyandikan isi sehingga hanya pihak dengan kunci yang sesuai yang bisa membacanya.
2. **Dekripsi** memerlukan kunci yang sesuai untuk membaca isi kembali. Hash saja tidak mengembalikan pesan.
3. **Hash** dokumen setelah dibuka dibandingkan dengan hash dokumen asli dari guru memakai cara hitung yang sama. Bandingkan versi yang sejenis, bukan versi tersandi dengan versi asli.

</details>

</details>

<details name="sesi-14">
<summary>Tahap 5 | Lab praktik: uji perubahan satu angka</summary>

## 5. Lab praktik: nama tetap, isi berubah

**Analisis:** kamu menerima jadwal dari guru. Prediksi apakah mengganti `08.00` menjadi `09.00` tanpa mengganti nama berkas akan mengubah hash.

**Praktik di Kali:** buat salinan di folder kosong baru di Home. Simpan sidik jari digitalnya **sekali saja**, sebelum mengedit. Periksa salinan sekarang, setelah mengganti satu angka, dan setelah mengembalikannya. Catat tiga hasil. Jangan sentuh berkas sumber atau memperbarui acuan di tengah percobaan.

<details>
<summary>Petunjuk | Simpan satu acuan dan ulangi pemeriksaannya</summary>

Mulai di `bahan-lab`. `cat` menyalin isi jadwal ke folder baru. `cd` berpindah ke sana. Jika ada kesalahan, berhenti sebelum mengedit.

```bash
lab=$(mktemp -d "$HOME/nara14-XXXXXX")
cat resmi/jadwal.txt > "$lab/jadwal.txt"
cd "$lab"
sha256sum jadwal.txt > acuan.sha256
sha256sum -c acuan.sha256
```

`-c` menghitung ulang hash berkas yang namanya tercantum di acuan, lalu membandingkannya. Catat hasil awal. Sekarang ubah **salinan**. `[.]` berarti titik biasa dalam pola pencarian.

```bash
sed -i 's/08[.]00/09.00/' jadwal.txt
sha256sum -c acuan.sha256
```

Jika hasil pemeriksaan menyebut hash tidak cocok, catat itu sebagai hasil eksperimen. Pesan **berkas tidak ditemukan** berbeda: periksa folder dahulu. Kembalikan angka dan cek sekali lagi.

```bash
sed -i 's/09[.]00/08.00/' jadwal.txt
sha256sum -c acuan.sha256
```

</details>

**Kreasi:** buat aturan singkat untuk memilih acuan jika ada orang asing mengirim berkas dan hash sekaligus. Gunakan contoh rekaan saja.

**Bukti praktik:** `14.5 | Awal: ... | Diubah: ... | Dikembalikan: ... | Acuan yang saya percaya: ... karena ...`

Sebelum mengecek, tandai penilaianmu tentang bukti dari pengirim: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** urutannya cocok, berbeda, lalu cocok lagi. Pada terminal berbahasa Inggris: `OK`, `FAILED`, `OK`. Jika selalu sama, pastikan salinan berubah dan acuan tidak dibuat ulang. Jika hasil terakhir masih berbeda, periksa spasi, baris baru, dan berkas yang kamu edit.

Hash yang cocok hanya menghubungkan isi dengan acuannya. Untuk memastikan versi guru, gunakan acuan dari jalur resmi guru. Kecocokan dengan hash dari pengirim asing tidak menjamin berkas aman.

</details>

</details>

<details name="sesi-14">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: mengapa kamu percaya pembandingnya?

Periksa alasan awalmu. Apakah kamu memikirkan asal tanda pembanding atau hanya kecocokannya? Bayangkan gurulah yang memberikan tanda lewat jalur resmi. Bagian mana dari penilaianmu yang berubah?

**Jawab dulu:** `14.6 | Tadi saya ... | Hal yang saya perhatikan: ... | Jika sumbernya guru, saya ... karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin karena dua tanda cocok, padahal keduanya dari pengirim yang sama. Jika pembandingnya dari guru, bukti kesamaan isi lebih kuat. Saya tetap tidak bisa menjamin semua isi aman hanya dari hash."

</details>

</details>

<details name="sesi-14">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: pilih satu pemeriksaan yang sering terlupa

Jadwalkan latihan memakai tabel tanda rekaan di tahap 3. Tentukan satu hal yang harus kamu sebut sebelum menyimpulkan hasil perbandingan. Tidak perlu mengunduh berkas.

**Rencanaku:** `14.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Nanti sore saya akan menyebut asal acuan lalu membandingkan dua salinan. Kalau langsung terpaku pada kode warna, saya tutup kolom tanda sampai bisa menyebut sumbernya."

</details>

</details>

Rujukan: [R22 - Microsoft Learn, konsep kriptografi](https://learn.microsoft.com/id-id/training/modules/describe-concepts-of-cryptography/) | [R52 - GNU, pemeriksaan SHA-256](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html).

[Sebelumnya](./13-risiko-web-owasp.md) | [Daftar sesi](../README.md) | [Lanjut ke 15: Berbagi di cloud](./15-berbagi-di-cloud.md)
