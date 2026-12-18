# 05. Sudah login, belum tentu boleh mengedit

**Lab hari ini:** buat daftar tanda terima dari tabel kelas tanpa menyertakan nilai atau komentar pribadi.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab), terminal di `bahan-lab` dan [tabel kelas](../bahan-lab/kelas.csv).

<details open name="sesi-05">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: kartu pelajar

Nara menunjukkan kartu pelajar di perpustakaan. Kartu itu mengenalkan Nara kepada petugas. Untuk membawa buku pulang, petugas masih harus melihat apakah buku itu boleh dipinjam.

## 2. Inti hak akses

- **Login** berarti masuk ke akun. **Autentikasi** adalah pemeriksaan bukti identitas saat masuk.
- **Otorisasi:** memeriksa apakah suatu tindakan diperbolehkan.
- **Peran:** tugas pengguna, misalnya murid atau guru.
- **Izin minimum:** memberi wewenang secukupnya agar tugas bisa selesai.

**Pindai cepat:** temukan istilah untuk memeriksa identitas saat masuk.

## 3. Temukan pola: pengguna yang sama, hasil berbeda

Nara sudah masuk ke portal. Membaca rapornya sendiri diperbolehkan. Mengubah nilai di rapor itu ditolak. Membaca rapor murid lain juga ditolak.

Apa yang berubah pada dua penolakan itu? Selain mengenali pengguna, informasi apa saja yang perlu diperiksa portal setiap kali menerima permintaan?

**Jawab dulu:** `05.3 | Penolakan pertama karena ... | Kedua karena ... | Aturan saya: ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** autentikasi.

Pada penolakan pertama, **tindakannya** berubah dari membaca menjadi mengubah. Pada penolakan kedua, yang berubah adalah **pemilik data**. Portal perlu mencocokkan siapa yang meminta, data milik siapa, dan tindakan yang diminta.

<details>
<summary>Pendalaman opsional: cara menentukan izin minimum</summary>

Izin membaca rapor sendiri tidak mencakup mengubah angka di dalamnya atau membaca rapor murid lain. Bahkan guru yang boleh mengubah nilai kelasnya belum tentu punya tugas di kelas lain.

Prinsip **izin minimum** berarti memberi izin secukupnya untuk menyelesaikan tugas. Coba hilangkan satu izin dalam pikiranmu. Jika pekerjaan tetap bisa selesai, biasanya izin itu tidak perlu diberikan. Izin yang terlalu luas bisa menyebabkan kebocoran atau perubahan yang tidak disengaja.

### Contoh dikerjakan

Di perpustakaan, murid boleh membaca daftar buku. Hanya pustakawan yang bertugas mengubah judul buku di daftar. Petugas akun mengurus bantuan masuk ke sistem.

1. Tentukan tindakan yang sedang dinilai: **mengubah judul**, bukan membaca daftar.
2. Periksa tugas masing-masing orang. Murid bisa memilih buku tanpa mengubah judul. Petugas akun bisa membantu login tanpa mengedit katalog.
3. Urutkan keputusan sesuai kolom: murid, pustakawan, petugas akun.

> Contoh jawaban: Mengubah judul: tidak / boleh / tidak. Murid tidak perlu mengedit judul untuk memilih buku. Kalau diberi izin itu, ia bisa salah mengubah daftar untuk semua orang.

</details>

</details>

</details>

<details name="sesi-05">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: isi tabel izin

**Tanpa melihat catatan**, gabungkan peran, tindakan, dan izin minimum. Nara ingin mengetahui nilainya. Guru bertugas memeriksa dan memperbaiki nilai kelas Nara. Petugas akun hanya membantu pemilik yang kehilangan akses.

| Tindakan | Nara, murid | Guru kelas Nara | Petugas akun |
| --- | --- | --- | --- |
| 1. Membaca nilai Nara | ... | ... | ... |
| 2. Mengubah nilai Nara | ... | ... | ... |
| 3. Menangani pemulihan akun murid | ... | ... | ... |

Tulis tiga jawaban per baris: **boleh** atau **tidak**. Urutannya selalu Nara, guru, petugas. Pilih satu jawaban "tidak" dan jelaskan apa yang bisa terjadi jika izin itu diberikan.

**Jawab dulu** tanpa menggambar ulang tabel:

```text
05.4
                    Nara / Guru / Petugas
1. Baca nilai:       ... / ...  / ...
2. Ubah nilai:       ... / ...  / ...
3. Pemulihan akun:   ... / ...  / ...
Saya menolak izin ... untuk ... karena ...
```

<details>
<summary>Cek jawaban tahap 4</summary>

| Tindakan | Murid | Guru | Petugas |
| --- | --- | --- | --- |
| Membaca nilai Nara | Boleh | Boleh | Tidak |
| Mengubah nilai Nara | Tidak | Boleh | Tidak |
| Menangani pemulihan akun murid | Tidak | Tidak | Boleh |

Nara adalah pemilik rapor, jadi ia bisa membaca. Guru kelas Nara harus bisa melihat nilai sebelum memperbaikinya. Petugas akun punya tugas berbeda. Ia membantu mengembalikan akses, tanpa perlu mengetahui atau mengubah nilai.

**Contoh alasan:** saya menolak izin membaca nilai untuk petugas akun karena tugasnya tetap bisa selesai tanpa melihat rapor pribadi. Jawaban lain juga tepat jika sesuai aturan dan menjelaskan dampak izin yang berlebihan.

</details>

</details>

<details name="sesi-05">
<summary>Tahap 5 | Lab praktik: buat daftar tanpa nilai</summary>

## 5. Lab praktik: bantuan satu hari

**Analisis:** kamu berperan sebagai guru. Nara hanya bertugas mencatat penerimaan rapor sampai sore. Buka [tabel kelas rekaan](../bahan-lab/kelas.csv). Pilih dua kolom yang ia butuhkan. Duga apakah jumlah murid harus berubah ketika kolom lain disisihkan.

**Praktik di Kali:** baca baris judul. Nomori kolom mulai dari 1. Tentukan dua nomor yang sesuai tugas Nara sebelum melanjutkan.

```bash
head -n 1 kelas.csv
```

**Artinya:** `head` membaca dari atas. `-n 1` meminta satu baris saja dari `kelas.csv`. Setiap koma di baris judul memisahkan dua nama kolom.

Simpan daftar terpisah di folder baru. Cocokkan kolom hasilnya dengan pilihanmu.

```bash
lab=$(mktemp -d "$HOME/nara05-XXXXXX")
cut -d, -f1,3 kelas.csv > "$lab/penerima.csv"
cat "$lab/penerima.csv"
head -n 1 kelas.csv
```

**Arti tiap baris:**

1. `mktemp -d` membuat folder baru di `$HOME` dengan nama berawalan `nara05-`. Enam `X` diganti karakter acak. `lab=$(...)` menyimpan alamatnya agar bisa dipakai lewat `$lab`.
2. `cut` memilih kolom dari `kelas.csv`. `-d,` berarti pemisahnya koma. `-f1,3` mengambil kolom 1 dan 3 saja. `>` menulis hasil ke `penerima.csv` di folder baru, bukan ke tabel asli.
3. `cat` menampilkan semua baris `penerima.csv`. Periksa judul dan isi tiap kolom.
4. `head -n 1` menampilkan lagi judul tabel **asli**. Bandingkan jumlah dan nama kolomnya dengan judul daftar baru.

**Kreasi:** hitung murid tanpa menghitung judul. Baca setiap baris hasil, bukan judul saja. Tulis petunjuk singkat tentang bagian yang boleh diisi Nara dan kapan tugasnya selesai. Jangan bagikan berkas.

**Bukti praktik:** `05.5 | Jumlah murid: ... | Kolom sebelum/sesudah: ... | Yang saya keluarkan: ... | Setelah tugas selesai: ...`

Sebelum mengecek, tandai pilihan izin untuk Nara: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika setelah `cut` layar kosong, hasilnya diarahkan ke berkas oleh `>`. Baca berkas tujuan dengan baris `cat`. Jika semua kolom ikut muncul, periksa koma setelah `-d` dan pastikan yang dibaca `penerima.csv`, bukan `kelas.csv`. Jangan menulis hasil ke berkas sumber.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** saat membaca `penerima.csv`:

```text
Murid,Diterima
Nara,Ya
Dita,Belum
Bayu,Ya
Sari,Belum
```

**Cara membaca:** baris pertama berisi dua judul. Empat baris di bawahnya adalah murid. Pada `Dita,Belum`, kata kedua menunjukkan status penerimaan, bukan nilai.

**Berhasil jika** keempat murid tetap ada tanpa nilai atau saran, sementara sumber masih punya empat kolom. Membuat daftar terbatas tidak mengubah izin berkas sumber.

**Praktik:** Nara cukup mengisi status penerimaan, tanpa izin pada daftar nilai. Sore hari guru memeriksa hasil lalu mencabut akses sementara. Ini menjaga kerahasiaan dan keutuhan data.

</details>

**Tantangan mandiri:** petugas hanya perlu jumlah rapor yang belum diterima. Dari `kelas.csv`, tampilkan kolom status saja di terminal, tanpa `>` dan tanpa nama murid. Hitung `Belum`, lalu tulis jawaban satu angka.

<details>
<summary>Cek tantangan mandiri</summary>

`cut -d, -f3 kelas.csv` memisahkan kolom dengan koma (`-d,`) dan menampilkan kolom ketiga saja (`-f3`). Abaikan judul `Diterima`. Ada **2** baris `Belum`. Petugas cukup menerima angka itu.

</details>

</details>

<details name="sesi-05">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: izin apa yang luput dari perhatian?

Bandingkan tugas Nara dengan izin yang kamu berikan. Apa yang kamu pikirkan saat memilih izin itu? Periksa apakah jawabanmu juga memperhitungkan kapan tugas berakhir.

**Jawab dulu:** `05.6 | Tadi saya ... | Yang saya perhatikan: ... | Yang akan saya cek lagi: ... karena ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin daftar terpisah sudah cukup. Saya ingat membatasi data, tetapi lupa membatasi waktunya. Lain kali saya tanyakan kapan izin itu harus berakhir."

</details>

</details>

<details name="sesi-05">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: pilih satu hal untuk diulang

Sebelum masuk minggu kedua, pilih bagian yang paling sering terlewat: siapa, tindakan, atau batas waktu. Jadwalkan satu contoh tugas sementara untuk melatih bagian itu.

**Rencanaku:** `05.7 | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sebelum sesi 06, saya akan membuat satu aturan izin untuk panitia kelas dan menentukan kapan izin berakhir. Jika bingung membuat cerita, saya pakai lagi contoh pembagian rapor."

</details>

</details>

Rujukan: [R12 - Microsoft Learn, autentikasi dan otorisasi](https://learn.microsoft.com/id-id/training/modules/describe-authentication-authorization-cybersecurity/).

[Sebelumnya](./04-verifikasi-dan-passkey.md) | [Daftar sesi](../README.md) | [Lanjut ke 06: Berkas dan izin di Kali](../minggu-2/06-windows-dan-linux.md)
