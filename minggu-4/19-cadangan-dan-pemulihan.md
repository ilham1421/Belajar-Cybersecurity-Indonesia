# 19. Bisakah cadanganmu dipakai kembali?

**Lab hari ini:** pulihkan berkas dari cadangan ke folder baru dan buktikan isinya cocok tanpa menimpa berkas lain.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), [jadwal resmi](../bahan-lab/resmi/jadwal.txt) dan ruang di Home. Pilih alat sendiri untuk menyalin dan memeriksa isi.

<details open name="sesi-19">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: foto papan tulis

Nara memotret jadwal di papan tulis. Setelah tulisan di papan dihapus, ia masih bisa membaca foto tadi dan menyalin jadwal ke kertas baru.

## 2. Inti cadangan dan pemulihan

- **Sinkronisasi** membuat perubahan di satu perangkat ikut muncul di perangkat lain.
- **Cadangan** (*backup*) adalah salinan yang disimpan agar data bisa diambil kembali saat ada masalah.
- **Pemulihan** (*restore*) berarti mengembalikan data dari cadangan.
- **Riwayat versi** menyimpan keadaan dokumen pada waktu yang berbeda.

**Pindai cepat:** temukan fitur yang menyimpan keadaan dokumen pada waktu berbeda.

## 3. Temukan pola: jadwal mana yang masih benar?

Pukul 07.00 guru memastikan kelas dimulai pukul **08.00**. Pukul 07.10 Nara keliru mengganti jam masuk di laptop. Perhatikan hasilnya.

| Saat diperiksa | Jadwal di laptop | Jadwal di HP yang tersinkron | Salinan terpisah dari pukul 07.00 |
| --- | --- | --- | --- |
| Sebelum salah ketik | 08.00 | 08.00 | 08.00 |
| Setelah salah ketik | 09.00 | 09.00 | 08.00 |

Dari mana Nara bisa mengambil jadwal yang benar? Simpulkan apa yang harus bisa dilakukan sebuah salinan agar berguna saat kamu salah mengedit.

**Jawab dulu:** `19.3 | Saya pakai ... | Dua perangkat belum cukup karena ... | Salinan yang berguna harus ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** riwayat versi.

Pakai salinan terpisah pukul 07.00. Sinkronisasi ikut menyalin kesalahan Nara ke HP. Untuk membatalkan kesalahan itu, Nara perlu versi yang benar dari sebelum pukul 07.10.

Sebagian layanan sinkronisasi juga menyediakan riwayat versi. Periksa apakah versi yang kamu perlukan masih tersedia dan benar-benar bisa dipulihkan.

<details>
<summary>Pendalaman opsional: cara memilih dan menguji cadangan</summary>

### Cadangan yang cocok dengan masalahnya

| Hal yang dikhawatirkan | Yang perlu tersedia |
| --- | --- |
| Salah mengubah dokumen pagi ini | Salinan dari sebelum kesalahan terjadi. |
| Laptop hilang | Salinan terpisah yang bisa diakses tanpa laptop tersebut. |
| Cadangan rusak atau tidak lengkap | Cara menguji salinan dan membandingkan isinya sebelum keadaan darurat. |

Dua nama berkas yang sama tidak menjamin isi atau waktunya sama. Saat menguji, pulihkan ke **salinan baru** agar versi yang masih ada tidak tertimpa.

### Contoh dikerjakan

Jadwal latihan sebenarnya "Senin, ruang A". Saat dicoba, hasil pemulihan terbuka tetapi isinya "Senin, ruang C".

1. Periksa apakah catatan bisa dibuka. Bisa.
2. Cocokkan dua unsur: harinya sama, ruangnya berbeda.
3. Tentukan hasil. Jika Nara mengandalkannya, ia akan datang ke ruang yang salah.

> Contoh jawaban: Hasil bisa dibuka, tetapi ruangnya C, seharusnya A. Pemulihan belum sesuai. Saya akan mencari cadangan dengan versi jadwal yang benar.

</details>

</details>

</details>

<details name="sesi-19">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: terbuka, tetapi isinya berbeda

**Tanpa melihat catatan**, gabungkan pemilihan versi dan pemeriksaan hasil. Guru memastikan jadwal yang benar adalah "Selasa, ruang D". Nara salah mengedit pukul 10.00. Ia punya cadangan pukul 09.50 yang masih benar dan salinan pukul 10.05 yang sudah ikut berubah.

Pilih sumber pemulihan dan tempat menaruh hasilnya agar pekerjaan yang ada tetap aman. Jika hasilnya terbaca "Selasa, ruang B", apakah pemulihan sudah berhasil?

**Jawab dulu:** `19.4 | Sumber: ... karena ... | Tempat hasil: ... | Berhasil/belum karena ...`

<details>
<summary>Cek jawaban tahap 4</summary>

Gunakan cadangan pukul 09.50 karena masih memuat jadwal yang benar. Pulihkan sebagai berkas baru agar versi yang ada tidak tertimpa. Hasil "Selasa, ruang B" belum sesuai. Harinya benar, tetapi ruangnya seharusnya D. Periksa kembali sumber dan cara menyalinnya.

</details>

</details>

<details name="sesi-19">
<summary>Tahap 5 | Lab praktik: pulihkan dan cocokkan berkas</summary>

## 5. Lab praktik: uji pemulihan jadwal

**Analisis:** Nara harus memulihkan jadwal tanpa menimpa dokumen yang masih ada. Duga apakah dua berkas di folder berbeda bisa memiliki hash yang sama. Tentukan bagian jadwal yang juga perlu diperiksa agar Nara tidak salah masuk kelas.

**Praktik mandiri di Kali:** buat folder kerja baru berisi `Cadangan` dan `Hasil`. Siapkan cadangan jadwal resmi, lalu cocokkan dengan sumber. Setelah itu anggap sumber tidak tersedia. Pulihkan ke `Hasil` **hanya dari Cadangan**. Jangan menghapus, memindahkan atau menimpa apa pun.

Buka berkas yang dipulihkan. Buktikan jam, ruang dan keutuhan isinya. Pastikan cadangan masih terbaca. Jangan memulihkan *snapshot* VM untuk tugas ini. Snapshot merekam keadaan mesin virtual, sehingga pemulihannya bisa memengaruhi pekerjaan lain juga.

<details>
<summary>Petunjuk jika buntu | Siapkan cadangan lalu tinggalkan folder sumber</summary>

Mulai di terminal dari `bahan-lab`. Gunakan folder baru karena `cp` bisa menimpa berkas bernama sama di tujuan. Jika pembuatan folder gagal, berhenti sebelum menyalin.

```bash
lab=$(mktemp -d "$HOME/nara19-XXXXXX")
mkdir "$lab/Cadangan" "$lab/Hasil"
cp resmi/jadwal.txt "$lab/Cadangan/"
sha256sum resmi/jadwal.txt "$lab/Cadangan/jadwal.txt"
```

**Arti tiap baris:**

1. `mktemp -d` membuat folder kerja baru di `$HOME`. Enam `X` diganti karakter acak. `lab=$(...)` menyimpan alamatnya agar bisa dipakai lewat `$lab`.
2. `mkdir` (*make directory*) membuat folder. Di sini ada dua alamat tujuan, jadi `Cadangan` dan `Hasil` dibuat berdampingan di dalam `$lab`.
3. `cp` (*copy*) menyalin dari sumber di kiri (`resmi/jadwal.txt`) ke folder di kanan (`"$lab/Cadangan/"`). Nama berkas tetap `jadwal.txt`. Sumber tidak dipindahkan.
4. `sha256sum` menghitung sidik jari isi jadwal asli dan cadangan. Bandingkan dua deretan karakter di kiri nama berkas.

Lanjut hanya jika kedua hash cocok. Sekarang anggap folder `resmi` tidak tersedia.

```bash
cd "$lab"
cp Cadangan/jadwal.txt Hasil/
cat Hasil/jadwal.txt
sha256sum Cadangan/jadwal.txt Hasil/jadwal.txt
```

**Arti tiap baris:**

1. `cd` (*change directory*) memindahkan lokasi kerja terminal ke `"$lab"`. Jika gagal, berhenti. Perintah berikutnya bergantung pada lokasi ini.
2. `cp` menyalin `jadwal.txt` dari `Cadangan` ke `Hasil`. Kali ini yang menjadi sumber adalah cadangan.
3. `cat` menampilkan isi jadwal yang dipulihkan di `Hasil`. Baca jam dan ruangnya.
4. `sha256sum` menghitung sidik jari cadangan dan hasil pemulihan. Cocokkan keduanya untuk memeriksa seluruh isi, termasuk bagian yang tidak kamu baca satu per satu.

</details>

**Kreasi:** pilih tempat cadangan lain yang tetap bisa dijangkau jika laptop tertinggal. Tidak perlu mengunggah apa pun.

**Bukti praktik:** `19.5 | Sumber pemulihan: ... | Jam/ruang: ... | Cadangan masih ada: ... | Hasil perbandingan: ... | Tempat alternatif: ...`

Sebelum mengecek, tandai penilaianmu atas hasil pemulihan: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika `cp` tidak menampilkan apa pun, lanjutkan ke pemeriksaan isi. Jika muncul pesan berkas tidak ditemukan, cek lokasi dengan `pwd` dan isi folder dengan `ls`. Setelah berpindah ke folder kerja, kamu seharusnya melihat `Cadangan` dan `Hasil`. Jika hash berbeda, periksa sumbernya dulu dan coba lagi di folder baru. Jangan menimpa cadangan.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** pemeriksaan terakhir dengan bahan latihan:

```text
c211f8fb5af95f178902dfc5c940aac83119085296d344d82b4cba0a21b8804c  Cadangan/jadwal.txt
c211f8fb5af95f178902dfc5c940aac83119085296d344d82b4cba0a21b8804c  Hasil/jadwal.txt
```

**Cara membaca:** di kiri ada 64 karakter sidik jari SHA-256. Di kanan ada lokasi berkas. Bandingkan **kedua deretan lengkap di terminalmu**. Nama folder memang berbeda. Cara penyimpanan akhir baris dapat membuat angka contoh berbeda dari yang kamu lihat.

**Berhasil jika** hasil pemulihan menunjukkan pukul 08.00 di ruang B, cadangan tetap ada, dan kedua hash cocok.

Dua salinan bisa sama-sama memuat jadwal yang salah. Itulah alasan jam dan ruang ikut diperiksa. Dua folder dan snapshot yang hanya ada di laptop ikut hilang jika laptop hilang. Cadangan sungguhan perlu tempat terpisah yang tetap bisa dijangkau.

</details>

**Tantangan mandiri:** anggap hasil pertama sudah dipakai orang lain. Pulihkan jadwal sekali lagi dari cadangan ke folder baru bernama `UjiKedua` di folder kerja. Biarkan `Hasil` tetap utuh. Tunjukkan bukti bahwa kedua hasil dan cadangan masih bisa dibaca dan isinya cocok.

<details>
<summary>Cek tantangan mandiri</summary>

Di folder kerja, `mkdir UjiKedua` membuat folder baru. Jika nama sudah ada atau perintah gagal, jangan lanjutkan penyalinan ke situ. Setelah berhasil, `cp Cadangan/jadwal.txt UjiKedua/` menyalin dari cadangan ke folder baru. `sha256sum Cadangan/jadwal.txt Hasil/jadwal.txt UjiKedua/jadwal.txt` membaca ketiga berkas dan menghitung sidik jarinya. Ketiga deretan harus sama.

</details>

</details>

<details name="sesi-19">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: hasilnya benar atau caranya sudah teruji?

Periksa kembali langkah pemulihanmu. Apakah kamu benar-benar membuka berkas di Hasil atau hanya mengandalkan isi yang kamu ingat? Apa yang bisa dibuktikan dengan hash dan apa yang masih perlu dibaca?

**Jawab dulu:** `19.6 | Tadi saya ... | Sumber yang benar-benar saya pakai: ... | Yang sudah atau belum terbukti: ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin berhasil karena kedua hash cocok. Saya baru sadar bahwa salinan bisa sama-sama salah versi. Saya perlu membuka Hasil dan mencocokkan isinya dengan jadwal resmi."

</details>

</details>

<details name="sesi-19">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: jadwalkan uji kecil yang bisa dinilai

Pilih waktu untuk mengulang pemulihan dari cadangan latihan dengan folder hasil baru. Tentukan dua bukti yang akan kamu periksa.

**Rencanaku:** `19.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Besok setelah sarapan, saya akan memulihkan jadwal ke folder baru dan memeriksa isi serta hash. Jika ada perbedaan, saya catat dulu berkas mana yang dipakai tanpa menimpa salinan lama."

</details>

</details>

Rujukan: [R28 - NCSC Inggris, menjaga dan memulihkan data](https://www.ncsc.gov.uk/collection/top-tips-for-staying-secure-online/protect-your-data) | [R41 - Oracle, snapshot VM](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html) | [R52 - GNU, SHA-256](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html).

[Sebelumnya](./18-catatan-aktivitas.md) | [Daftar sesi](../README.md) | [Lanjut ke 20: Simulasi insiden](./20-simulasi-insiden.md)
