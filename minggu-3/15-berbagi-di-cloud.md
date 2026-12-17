# 15. Berbagi dokumen di cloud

**Lab hari ini:** buat berkas pameran yang siap dibaca pengunjung dan periksa apa yang masih terlihat.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [catatan pameran](../bahan-lab/pameran.txt). Pilih alat lokal untuk memisahkan isi publik. Tidak perlu akun cloud.

<details open name="sesi-15">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: loker sewaan

Bayangkan menyewa loker. Penyedia merawat tempat dan kuncinya. Kamu menentukan siapa yang boleh memakai loker dan apakah orang itu boleh mengambil barang atau hanya melihat isinya.

## 2. Inti berbagi di cloud

- **Cloud** menyediakan layanan melalui jaringan. Misalnya, lewat Google Drive, Nara dan teman-temannya bisa mengerjakan dokumen yang sama dari HP dan laptop.
- **Cakupan akses** menentukan siapa yang boleh membuka dokumen.
- **Peran** menentukan apa yang boleh dilakukan setelah dokumen terbuka.
- **Tanggung jawab bersama:** penyedia menjaga sistemnya, sedangkan pengguna menjaga akun dan mengatur izin berbagi.

**Pindai cepat:** istilah mana yang menentukan tindakan setelah dokumen terbuka?

## 3. Temukan pola: satu teman, dua tautan

Nara mengirim dua tautan hanya kepada Dita. Dita meneruskannya kepada Bayu. Bayu tidak punya izin lain pada kedua dokumen.

| Pengaturan | Hasil saat Bayu membuka |
| --- | --- |
| A. Hanya Dita yang diundang sebagai editor | Bayu tidak mendapat akses. |
| B. Siapa saja yang punya tautan menjadi pelihat | Bayu bisa membaca, tetapi tidak bisa mengedit. |

Mengapa jumlah penerima pesan awal sama, tetapi hasilnya berbeda? Rumuskan dua hal yang perlu kamu periksa sebelum berbagi.

**Jawab dulu:** `15.3 | Hasilnya berbeda karena ... | Sebelum berbagi saya cek ... dan ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** peran.

Pada A, izin mengedit melekat pada akun Dita. Meneruskan tautan tidak memindahkan izin itu ke Bayu. Pada B, Bayu cukup punya tautannya untuk membaca. Peran pelihat tetap membatasi apa yang bisa ia lakukan.

### Dua keputusan saat berbagi

**Pertama, siapa yang bisa membuka?** Dengan akses terbatas, hanya akun yang diberi izin yang bisa membuka dokumen. Dengan "siapa saja yang punya tautan", orang yang mendapat terusannya pun bisa memperoleh akses sesuai pengaturan tautan. Mengirim tautan lewat chat pribadi tidak mengubah pengaturan itu.

**Kedua, apa yang boleh mereka lakukan?** Pilih peran paling kecil yang cukup untuk tugasnya.

| Peran | Yang bisa dilakukan pada dokumen latihan |
| --- | --- |
| Tanpa akses | Tidak bisa membukanya. |
| Pelihat | Membaca isi tanpa mengubahnya. |
| Pengomentar | Membaca dan memberi komentar tanpa mengubah teks utama secara langsung. |
| Editor | Mengubah isi, termasuk menambah atau menghapus tulisan. |

<details>
<summary>Pendalaman opsional: contoh memilih peran untuk guru</summary>

### Contoh dikerjakan

Guru ingin menandai dua kalimat yang kurang jelas. Nara sendiri yang akan memperbaiki tulisan.

1. Guru perlu bisa membuka dokumen, jadi Nara mengundang akun guru.
2. Pelihat tidak bisa meninggalkan catatan. Editor bisa mengubah seluruh tulisan, padahal tugas guru hanya memberi masukan.

> Contoh jawaban: Saya mengundang akun guru sebagai pengomentar. Guru bisa menunjukkan kalimat yang perlu diperbaiki tanpa mengubah tulisan Nara.

</details>

</details>

</details>

<details name="sesi-15">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: izin kelompok

**Tanpa melihat catatan**, gabungkan cakupan akses dan peran minimum. Awalnya hanya Nara yang bisa membuka dokumen. Tugas ini khusus kelompok. Jangan membagikan berkas sungguhan.

| Orang | Tugas |
| --- | --- |
| Dita | Membaca hasil akhir sebelum presentasi. |
| Bayu | Memberi saran tanpa mengubah tulisan. |
| Sari | Menulis bagian penutup bersama Nara. |
| Orang di luar kelas | Tidak terlibat dalam tugas. |

Tentukan izin yang cukup untuk setiap orang di tabel. Pilih siapa yang boleh mendapat akses melalui tautan dan jelaskan alasannya.

**Jawab dulu:**

```text
15.4
1. Dita: ... | Bayu: ... | Sari: ... | Orang luar: ...
2. Tautan: ... karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **Dita: pelihat** karena cukup membaca. **Bayu: pengomentar** agar bisa memberi saran. **Sari: editor** karena harus menulis bagian penutup. **Orang luar: tanpa akses** karena tidak terlibat.
2. **Hanya orang yang diundang.** Dokumen khusus kelompok, jadi pemilik tautan di luar kelompok tidak otomatis boleh membaca.

</details>

</details>

<details name="sesi-15">
<summary>Tahap 5 | Lab praktik: pisahkan dokumen publik dan pribadi</summary>

## 5. Lab praktik: pameran hasil kelompok

**Analisis:** sekolah ingin memberi pengunjung akses baca sampai Jumat. Buka [catatan panitia](../bahan-lab/pameran.txt). Tandai bagian yang tetap bisa dibaca orang luar jika seluruh berkas dibagikan sebagai pelihat.

**Praktik di Kali:** buat berkas baru untuk pengunjung di Home. Masukkan hanya lima baris dari `Kegiatan` sampai `Biaya`. Buka kembali dan periksa tiga penanda internal: `SISWA-`, `KONTAK-` dan `Catatan internal`. Lalu baca semua baris dari sudut pandang pengunjung. Tidak perlu mengunggah apa pun.

<details>
<summary>Petunjuk | Pilih bagian publik lalu cari penanda internal</summary>

Di terminal dari `bahan-lab`, `sed -n` dengan `p` mencetak hanya rentang antara dua penanda, termasuk kedua baris batas. `grep -Ec` menghitung baris yang cocok dengan salah satu pola yang dipisahkan `|`.

```bash
lab=$(mktemp -d "$HOME/nara15-XXXXXX")
sed -n '/^Kegiatan:/,/^Biaya:/p' pameran.txt > "$lab/pengunjung.txt"
cat "$lab/pengunjung.txt"
grep -Ec 'SISWA-|KONTAK-|Catatan internal' "$lab/pengunjung.txt"
```

Jika `grep` mencetak `0`, tidak ada penanda yang cocok. Itu tidak menjamin isi lengkap atau bebas data pribadi. Pastikan berkas tidak kosong dan baca isinya.

</details>

**Kreasi:** buat aturan untuk dua dokumen: siapa yang mendapat akses, perannya, dan kapan akses pengunjung berakhir.

**Bukti praktik:** `15.5 | Jumlah baris isi: ... | Jumlah baris dengan penanda internal: ... | Izin asli/publik: ... | Setelah Jumat: ...`

Sebelum mengecek, tandai pilihanmu tentang dokumen dan izin pengunjung: `yakin` atau `ragu`.

<details>
<summary>Cek hasil lab tahap 5</summary>

**Berhasil jika** berkas pengunjung memuat kegiatan, kode, waktu, tempat, dan biaya tanpa identitas atau catatan panitia. Tidak ada baris yang cocok dengan ketiga penanda tadi. Kalau ada yang tertinggal, perbaiki berkas pengunjung, bukan sumbernya. Membuat berkas lokal belum mengubah izin di cloud.

**Praktik:** batasi naskah asli untuk kelompok. Turunkan peran Bayu dan Sari menjadi pelihat seperti Dita. Beri pengunjung akses baca hanya ke dokumen pameran. Setelah Jumat, Nara mencabut akses pengunjung. Penyedia menjaga layanan penyimpanan tetap berjalan, sedangkan Nara yang tahu kapan pameran selesai.

</details>

</details>

<details name="sesi-15">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: bagaimana jika kamu jadi pengunjung?

Baca jawabanmu dari sudut pandang pengunjung. Apa yang masih bisa kamu baca dengan izin yang kamu usulkan? Cocokkan dengan tujuan awalmu melindungi data kelompok.

**Jawab dulu:** `15.6 | Tadi saya ... | Dari sisi pengunjung terlihat ... | Saya pertahankan atau ubah ... karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin peran pelihat cukup. Setelah membayangkan diri sebagai pengunjung, saya sadar nomor telepon masih terbaca. Saya perlu memeriksa isi dokumen sebelum memilih peran."

</details>

</details>

<details name="sesi-15">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: tentukan kapan harus mengecek lagi

Buat rencana singkat untuk meninjau izin dokumen rekaan. Pilih pemicu sebelum pameran dan sesudah pameran. Siapkan cara mengingat pemeriksaan kedua tanpa membagikan dokumen sungguhan.

**Rencanaku:** `15.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Hari ini saya akan menulis dua kotak cek di kertas: isi dan penerima sebelum pameran, izin yang berakhir setelah Jumat. Jika mudah lupa bagian kedua, saya taruh pengingat di halaman sesi 16."

</details>

</details>

Rujukan: [R23 - Google Drive, hak berbagi](https://support.google.com/drive/answer/7166529?hl=id) | [R24 - Microsoft Learn, tanggung jawab di cloud](https://learn.microsoft.com/id-id/training/modules/describe-cloud-compute/).

[Sebelumnya](./14-enkripsi-dan-hash.md) | [Daftar sesi](../README.md) | [Lanjut ke 16: AI dan privasi](../minggu-4/16-ai-dan-privasi.md)
