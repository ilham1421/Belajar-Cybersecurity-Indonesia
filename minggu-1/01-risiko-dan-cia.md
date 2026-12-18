# 01. Melindungi rapor Nara

**Lab hari ini:** ubah satu angka pada salinan rapor. Buktikan apakah dua berkas berukuran sama selalu punya isi yang sama.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal dan [rapor rekaan](../bahan-lab/rapor.txt). Buka terminal di salinan lokal `bahan-lab`. Jika belum siap, ikuti [Materi 00](../00-persiapan-lab.md). Kita kerjakan satu langkah setiap kali.

<details open name="sesi-01">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: rapor kertas

Bayangkan rapor kertas. Kamu ingin rapor itu hanya dibaca orang yang berhak, nilainya tetap benar, dan rapornya ada saat dibutuhkan. Tiga hal ini juga penting untuk rapor digital.

## 2. Inti keamanan siber

Keamanan siber berarti menjaga data, perangkat, dan layanan digital. **Risiko** menggabungkan dua hal: seberapa mungkin masalah terjadi dan seberapa besar akibatnya. Contohnya, nilai pribadi bisa tersebar jika rapor dikirim ke grup yang salah.

- **Aset** adalah sesuatu yang perlu dijaga, misalnya nilai, akun murid, atau situs sekolah.
- **Kerahasiaan:** hanya orang yang berhak boleh membaca.
- **Keutuhan:** isi tetap benar dan tidak berubah tanpa izin.
- **Ketersediaan:** orang yang berhak bisa memakainya saat perlu.

**Pindai cepat:** cari istilah yang cocok dengan "isi tetap benar".

## 3. Temukan pola: satu grup, dua dokumen

**Coba sekarang:** tampilkan isi rapor di Kali.

```bash
cat rapor.txt
```

**Artinya:** `cat` berasal dari *concatenate* (menggabungkan). Di sini hanya ada satu berkas, `rapor.txt`, jadi terminal menampilkan seluruh isinya tanpa mengubahnya.

Bayangkan seluruh grup sekolah bisa membaca kedua baris itu. Jadwal untuk umum, sedangkan nilai hanya untuk Nara, keluarga, dan guru. Tidak ada isi yang berubah.

Baris mana yang boleh kamu salin ke pengumuman kelas? Simpulkan aturan sebelum membagikan dokumen. Jangan kirim apa pun.

**Jawab dulu:** `01.3 | Yang perlu dibandingkan: ... dengan ... | Aturan saya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** keutuhan.

Salin jadwal saja. Bandingkan **siapa yang berhak membaca** dengan **siapa yang bisa membuka**. Ketika seluruh grup bisa membaca nilai Nara, kerahasiaan terganggu meskipun angkanya benar.

<details>
<summary>Pendalaman opsional: CIA, ancaman, dan risiko</summary>

Tiga tujuan di atas sering disebut **CIA Triad**. Hurufnya berasal dari nama masing-masing tujuan dalam bahasa Inggris.

| Pertanyaan yang kamu pakai | Tujuan keamanan | Tanda ada masalah |
| --- | --- | --- |
| Siapa yang boleh melihat? | C: *Confidentiality* (kerahasiaan) | Orang yang tidak berhak bisa membaca. |
| Apakah isinya masih benar? | I: *Integrity* (keutuhan) | Isi berubah tanpa izin atau karena kesalahan. |
| Bisa dipakai saat diperlukan? | A: *Availability* (ketersediaan) | Orang yang berhak justru tidak bisa mengaksesnya. |

### Bedakan kelemahan, ancaman, dan risiko

Misalnya, sekolah menyimpan rapor pribadi di balik satu tautan. Perhatikan bedanya:

- **Kelemahan:** apa yang membuat masalah mudah terjadi? Pengaturan dokumen mengizinkan siapa pun yang punya tautan untuk membaca rapor.
- **Ancaman:** apa yang bisa merugikan Nara? Seseorang bisa meneruskan tautan ke luar keluarga tanpa izin.
- **Risiko:** seberapa mungkin orang yang tidak berhak membaca rapor dan seberapa berat akibatnya? Kalau tautan masuk ke grup besar, peluangnya meningkat. Nilai pribadi Nara bisa diketahui banyak orang.

### Contoh lain yang sudah dikerjakan

Jadwal kelas masih bisa dibaca semua murid, tetapi jam masuk berubah dari 08.00 menjadi 09.00 karena salah salin.

1. Cari petunjuk: jadwal masih terbuka, tetapi **isinya berubah**.
2. Pilih tujuan: masalah utamanya keutuhan. Kita tidak punya bukti bahwa jadwal bocor.
3. Pilih tindakan yang memperbaiki masalah itu. Menambah sandi tidak akan membetulkan jam yang salah.

> Contoh jawaban: Keutuhan, karena jam di jadwal berbeda dari catatan guru. Cocokkan dengan catatan guru dan perbaiki jamnya.

</details>

</details>

</details>

<details name="sesi-01">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: tiga masalah rapor

**Tanpa melihat catatan**, ingat ketiga tujuan keamanan. Cocokkan setiap kejadian dengan satu tujuan, lalu pilih tindakan yang memperbaiki masalah itu. Pakai istilah Indonesia saja.

1. Rapor pribadi Nara seharusnya hanya dibaca Nara, keluarganya, dan guru yang berwenang, tetapi semua orang di grup sekolah bisa membukanya.
2. Nilai 80 berubah menjadi 08 karena salah ketik.
3. Situs rapor tidak bisa dibuka saat Nara memerlukan rapornya untuk mendaftar sekolah.

**Jawab dulu** di chat atau kertas:

```text
01.4
1. Tujuan: ... | Petunjuk: ... | Tindakan: ...
2. Tujuan: ... | Petunjuk: ... | Tindakan: ...
3. Tujuan: ... | Petunjuk: ... | Tindakan: ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

1. **Kerahasiaan.** Seluruh grup bisa membaca rapor pribadi. Batasi izin ke Nara, keluarganya, dan guru yang berwenang. Memperbaiki nilainya tidak akan menghentikan orang lain membaca.
2. **Keutuhan.** Angka 08 berbeda dari nilai asli 80. Guru bisa mencocokkan nilai dengan catatan asli lalu memperbaikinya. Kesalahan yang tidak disengaja pun bisa mengganggu keutuhan.
3. **Ketersediaan.** Nara berhak membaca tetapi tidak bisa mengambil rapor tepat waktu. Sekolah bisa menyediakan salinan resmi melalui petugas yang memeriksa identitas penerima. Tidak perlu menjadikannya terbuka untuk umum.

</details>

</details>

<details name="sesi-01">
<summary>Tahap 5 | Lab praktik: ubah dan periksa salinan rapor</summary>

## 5. Lab praktik: rapor yang salah ketik

**Analisis:** kalau salinan bisa dibuka, apakah isinya pasti sama dengan aslinya? Buat dugaan sebelum mencoba.

**Praktik di Kali:** gunakan jendela terminal tahap 3. Kalau langsung ke lab, buka terminal di `bahan-lab` dan baca `cat rapor.txt` dahulu.

**1. Buat salinan yang salah ketik.** Jalankan satu baris setiap kali. Jika folder baru gagal dibuat, berhenti sebelum baris kedua.

```bash
lab=$(mktemp -d "$HOME/nara01-XXXXXX")
sed 's/80/08/' rapor.txt > "$lab/salinan.txt"
cat "$lab/salinan.txt"
```

**Arti tiap baris:**

1. `mktemp -d` membuat folder baru di `$HOME` (Home kamu). Enam `X` diganti karakter acak. `$(...)` mengambil alamat folder itu, lalu `lab=` menyimpannya dengan nama `lab`.
2. `sed` menyunting teks yang dibaca dari `rapor.txt`. Pola `'s/80/08/'` berarti ganti (`s`) kemunculan pertama `80` di tiap baris dengan `08`. `>` menulis hasil ke `salinan.txt` di folder `$lab`. Jika berkas tujuan sudah ada, isinya akan tertimpa.
3. `cat` menampilkan isi salinan. `"$lab/salinan.txt"` berarti berkas `salinan.txt` di folder yang dibuat pada baris pertama. Cocokkan angkanya dengan rapor asli.

Dua baris pertama biasanya tidak mencetak apa pun. Kalau muncul kesalahan, berhenti dan kirim `01.5 | Langkah 1 | Yang muncul: ...` tanpa jalur pribadimu.

**2. Uji dugaanmu.** Ketiga perintah membaca rapor asli terlebih dahulu, lalu salinan. Tidak ada yang mengubah isi berkas.

```bash
stat -c '%s byte' rapor.txt "$lab/salinan.txt"
diff rapor.txt "$lab/salinan.txt"
sha256sum rapor.txt "$lab/salinan.txt"
```

**Arti tiap baris:**

1. `stat` menampilkan informasi berkas. `-c` memilih format tampilan. Dalam `'%s byte'`, `%s` diganti angka ukuran berkas. **Byte** adalah satuan ukuran data, bukan jumlah baris. Bandingkan dua angka yang muncul.
2. `diff` mencari perbedaan baris. Di hasilnya, `<` menandai isi asli dan `>` menandai isi salinan. Di sini `>` hanya penanda di layar, bukan perintah menulis berkas.
3. `sha256sum` menghitung **hash**, semacam sidik jari isi berkas. **SHA-256** adalah nama cara menghitungnya. Bandingkan seluruh deretan karakter di kiri, bukan nama berkas di kanan.

Mana yang bisa menunjukkan letak salah ketik?

**3. Perbaiki salinan.** Sebelum menekan Enter, pastikan yang akan diedit adalah `salinan.txt`, bukan `rapor.txt`.

```bash
sed -i 's/08/80/' "$lab/salinan.txt"
sha256sum rapor.txt "$lab/salinan.txt"
```

**Arti tiap baris:**

1. `sed -i` menyimpan perubahan langsung di berkas yang disebut. `'s/08/80/'` mengganti `08` pertama pada tiap baris yang cocok menjadi `80`.
2. `sha256sum` menghitung ulang sidik jari rapor asli dan salinan. Periksa apakah keduanya sekarang cocok.

**Kreasi:** pilih satu baris untuk seluruh kelas. Baca hasilnya sebelum memutuskan apakah pengumuman layak dibagikan. Jangan kirim berkasnya.

```bash
grep '^Jadwal' rapor.txt > "$lab/pengumuman.txt"
cat "$lab/pengumuman.txt"
```

**Arti tiap baris:**

1. `grep` mencari baris yang cocok di `rapor.txt`. Pada `'^Jadwal'`, tanda `^` berarti awal baris. Hanya baris yang dimulai dengan `Jadwal` yang ditulis oleh `>` ke `pengumuman.txt` di folder kerja.
2. `cat` menampilkan seluruh isi pengumuman. Periksa apakah ada nilai pribadi yang ikut tersalin.

**Bukti praktik:** `01.5 | Ukuran sama/beda: ... | Angka asli/salinan: ... | Hash sebelum/sesudah perbaikan: ... | Isi pengumuman: ... | Tujuan keamanan yang saya jaga: ...`

Tandai kesimpulanmu `yakin` atau `ragu` sebelum mengecek.

<details>
<summary>Jika hasil berbeda</summary>

Jika `diff` tidak menampilkan apa pun dan tidak ada pesan kesalahan, ia tidak menemukan perbedaan. Periksa apakah kamu membandingkan asli dengan salinan **sebelum** memperbaikinya. Kalau kedua nama sama, yang kamu bandingkan hanya satu berkas dengan dirinya sendiri.

Jika ukuran di laptopmu berbeda dari contoh, bandingkan dulu dua ukuran milikmu. Cara menyimpan akhir baris bisa memengaruhi ukuran dan hash. Jangan menyunting sumber untuk mengejar angka contoh.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** `stat` lalu `diff` sebelum perbaikan:

```text
35 byte
35 byte
2c2
< Nilai Nara: 80
---
> Nilai Nara: 08
```

**Cara membaca:** ukurannya sama. `2c2` berarti baris 2 pada berkas pertama berbeda dari baris 2 pada berkas kedua. Di atas pemisah `---` ada nilai asli, di bawahnya nilai salinan. `diff` menunjukkan letaknya, sedangkan hash hanya memberi pembanding untuk keseluruhan isi.

**Berhasil jika** hash berbeda sebelum perbaikan dan sama sesudahnya. Pengumuman hanya berisi jadwal.

Kedua berkas bisa dibuka (**ketersediaan**), tetapi sempat berbeda isi (**keutuhan**). Memisahkan nilai dari pengumuman menjaga **kerahasiaan**. Tetap baca pengumuman: pencarian satu kata saja bisa melewatkan angka tanpa label.

</details>

**Tantangan mandiri:** temanmu mengira pengumuman rusak karena isinya berbeda dari rapor. Pakai `diff` untuk membandingkan rapor asli dengan pengumuman di folder kerja. Tunjukkan baris yang hilang dan putuskan apakah perlu dikembalikan.

<details>
<summary>Cek tantangan mandiri</summary>

`diff rapor.txt "$lab/pengumuman.txt"` membaca rapor lebih dulu, lalu pengumuman. Hasil `2d1` dan `< Nilai Nara: 80` menunjukkan baris kedua rapor tidak ada dalam pengumuman. Huruf `d` menjelaskan perbedaannya, tidak menghapus apa pun. Nilai pribadi memang harus tetap di luar pengumuman.

</details>

</details>

<details name="sesi-01">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: apa yang benar-benar kamu periksa?

Bandingkan dugaanmu dengan angka yang terbaca. Pemeriksaan mana yang menemukan kesalahan: membuka satu berkas atau membandingkan keduanya?

**Jawab dulu:** `01.6 | Tadi saya ... | Petunjuk yang saya pakai atau lewatkan: ... | Lain kali saya ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin karena ukuran berkas sama. Setelah membandingkan barisnya saya melihat salah ketik. Lain kali saya cocokkan isi dengan sumber resmi."

</details>

</details>

<details name="sesi-01">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: dua menit untuk satu dokumen

Pilih dokumen rekaan. Jadwalkan dua menit untuk menyebutkan satu risiko bagi setiap tujuan keamanan. Mulai dari risiko yang paling mudah kamu lewatkan. Siapkan versi singkat jika waktumu sempit.

**Rencanaku:** `01.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Setelah makan malam, saya akan menyebutkan tiga risiko pada rapor dalam dua menit. Kalau terburu-buru, saya mulai dari satu contoh tentang siapa yang bisa membacanya."

</details>

</details>

Rujukan: [R01 - Microsoft Learn, dasar keamanan siber](https://learn.microsoft.com/id-id/training/paths/describe-basic-concepts-of-cybersecurity/) | [R52 - GNU, menghitung dan memeriksa SHA-256](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html).

[Sebelumnya: 00 - Persiapan bahan](../00-persiapan-lab.md) | [Daftar sesi](../README.md) | [Lanjut ke 02: Phishing](./02-phishing.md)
