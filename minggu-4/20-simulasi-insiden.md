# 20. Simulasi akhir: ada login yang tidak dikenal

**Lab hari ini:** buat dua urutan waktu dari satu log (catatan kejadian) rekaan. Tulis laporan insiden yang bisa dicocokkan dengan bukti.

**Alat dan bahan:** [Kali di VirtualBox](../README.md#siapkan-lab) dan [riwayat rekaan](../bahan-lab/riwayat.csv), kasus B. Pilih alat dan urutan kerjamu sendiri. Coba tanpa petunjuk terlebih dahulu.

<details open name="sesi-20">
<summary>Tahap 1-3 | Tutup bagian ini sebelum latihan ingatan</summary>

## 1. Analogi: bel pintu dan buku tamu

Bel berbunyi saat seseorang ingin masuk ke gedung. Di meja petugas ada buku yang mencatat jam masuk para tamu. Bunyi bel dan isi buku memberi informasi yang berbeda.

## 2. Inti penanganan insiden

- **Permintaan persetujuan** meminta keputusanmu tentang suatu percobaan masuk.
- **Login berhasil** di riwayat akun berarti layanan sudah memberikan akses.
- **Insiden keamanan** adalah kejadian yang mengancam atau mengganggu keamanan.
- **Pemulihan akun** adalah cara resmi untuk mendapatkan kembali akses saat kamu tidak bisa masuk.

**Pindai cepat:** cari istilah untuk mendapatkan kembali akses saat tidak bisa masuk.

## 3. Temukan pola: dua pemberitahuan

Nara tidak sedang mencoba masuk. Ia melihat dua catatan ini di aplikasi resmi.

| Pukul | Catatan |
| --- | --- |
| 07.45 | Login berhasil dari perangkat yang tidak dikenali Nara. |
| 07.50 | Nara menolak permintaan persetujuan masuk. |

Teman Nara menyimpulkan, "Sudah ditolak, berarti sejak tadi tidak ada yang berhasil masuk." Apakah urutan waktu mendukung kesimpulan itu? Buat aturan untuk membaca dua kejadian seperti ini.

**Jawab dulu:** `20.3 | Saya setuju/tidak karena ... | Saat membaca riwayat, saya cek ...`

<details>
<summary>Cek jawaban tahap 3</summary>

**Hasil pindai:** pemulihan akun.

Tidak. Layanan mencatat akses berhasil pukul 07.45. Penolakan pukul 07.50 berlaku untuk permintaan itu saja. Cocokkan waktu, jenis kejadian, dan hasil setiap baris. Kita belum tahu siapa yang masuk atau apakah kedua kejadian berkaitan.

Nara bisa segera menolak permintaan asing, menjaga kode tetap pribadi, dan mencari bantuan lewat aplikasi atau kontak resmi. Tidak perlu menunggu tahu siapa pelakunya.

<details>
<summary>Pendalaman opsional: panduan respons dan contoh laporan</summary>

### Memilih tindakan sesuai kondisi

| Kondisi | Tindakan dan alasannya |
| --- | --- |
| Muncul permintaan yang tidak kamu buat | Tolak. Jangan beri persetujuan atau kode sekali pakai kepada orang lain. |
| Ada kabar tentang masalah akun | Buka aplikasi resmi sendiri dari perangkat tepercaya. Periksa waktu, jenis kegiatan, dan hasilnya. |
| Ada aktivitas asing dan kamu masih bisa masuk | Segera ikuti prosedur pengamanan resmi. Periksa sandi, perangkat yang masih terhubung, verifikasi tambahan, dan metode pemulihan. Untuk akun sekolah, libatkan petugas yang berwenang. |
| Kamu sudah tidak bisa masuk | Gunakan jalur pemulihan resmi atau bantuan pengelola akun. Setelah akses kembali, periksa apakah pengaturannya masih benar. |

Saat melapor, pisahkan **apa yang diketahui**, **apa yang sudah dilakukan**, dan **bantuan yang masih diperlukan**. Jangan menulis tindakan yang baru direncanakan seakan sudah selesai.

### Contoh dikerjakan

Gunakan contoh lain dari tugas kelompok. Nara melihat dokumen yang seharusnya terbatas ternyata bisa dibuka siapa saja yang memiliki tautan. Sebagai pemilik, ia sudah membatasi kembali aksesnya. Ia tidak tahu apakah ada orang luar yang sempat membaca.

1. **Contoh keputusan:** "Saya batasi akses karena tugas ini hanya untuk anggota kelompok." Tindakan itu cukup beralasan meskipun belum diketahui apakah ada orang luar yang membaca.
2. **Untuk laporan**, catat pengaturan awal yang terlihat, tindakan yang sudah selesai, dan bantuan yang dibutuhkan untuk memeriksa daftar penerima.

> Contoh laporan: Pukul 08.00 saya melihat tugas kelompok bisa dibuka siapa saja yang memiliki tautan. Saya sudah membatasi akses ke akun yang diundang. Mohon bantu periksa apakah daftar penerima sudah sesuai anggota kelompok.

</details>

</details>

</details>

<details name="sesi-20">
<summary>Buka tahap 4 setelah menjawab tahap 3</summary>

## 4. Tantangan ingatan: bantuan dari nomor asing

**Tanpa melihat catatan**, gabungkan perlindungan kode sekali pakai, pemeriksaan fakta, dan pemulihan akun. Sebuah pesan meminta Nara mengirim kode verifikasi agar akun sekolahnya "dipulihkan". Pesan itu menyertakan tautan. Nara belum tahu apakah akunnya bermasalah.

Apa yang harus ditolak? Dari mana Nara memeriksa keadaan akun? Jika ternyata ia tidak bisa masuk, jalur bantuan mana yang dipakai?

**Jawab dulu:** `20.4 | Saya tolak ... karena ... | Saya periksa lewat ... | Jika tidak bisa masuk, saya ...`

<details>
<summary>Cek jawaban tahap 4</summary>

Jangan kirim kode atau memakai tautan dari pesan tersebut. Buka sendiri aplikasi resmi dari perangkat tepercaya. Jika tidak bisa masuk, pilih pemulihan resmi atau hubungi petugas sekolah melalui kontak yang sudah dikenal. Setelah akses kembali, pastikan alamat pemulihan dan cara verifikasinya masih benar.

</details>

</details>

<details name="sesi-20">
<summary>Tahap 5 | Lab praktik: susun bukti dan laporan insiden</summary>

## 5. Lab praktik: login asing dan telepon mendadak

**Analisis:** Nara tidak memulai login dan tidak mengenali perangkat baru. Pakai **kasus B** di [riwayat rekaan](../bahan-lab/riwayat.csv). Duga apakah kejadian pertama juga yang pertama diketahui Nara. Bedakan jam kegiatan berlangsung (`Terjadi`) dari jam Nara mengetahui kegiatan itu (`Diketahui`). Jangan membuka akun atau menghubungi siapa pun.

**Praktik mandiri di Kali:** buat dua urutan dari baris kasus B yang sama. Urutan pertama berdasarkan `Terjadi`, kedua berdasarkan `Diketahui`. Jangan mengubah log asli.

1. Catat kejadian pertama dari masing-masing hasil. Temukan baris dengan dua jam berbeda. Hitung berapa menit berlalu sebelum Nara mengetahuinya.
2. Gunakan kolom `Diketahui` untuk memilih tindakan pada tiap waktu. Bedakan tindakan yang sudah tercatat dari yang kamu usulkan. Nara belum mengganti sandi.
3. Simpan laporan tiga kalimat sebagai berkas baru di Home Kali. Buka ulang dan cocokkan setiap waktu serta tindakan dengan tabel. Jangan mengirimnya.

<details>
<summary>Petunjuk jika buntu | Gunakan kembali cara dari sesi 18</summary>

Jalankan dari `bahan-lab`. Pertahankan semua kolom agar dua jam tetap berdampingan. Semua waktu di log ini berada pada hari dan zona waktu yang sama.

```bash
head -n 1 riwayat.csv
grep '^B,' riwayat.csv | sort -t, -k2,2
grep '^B,' riwayat.csv | sort -t, -k3,3
```

**Arti tiap baris:**

1. `head -n 1` menampilkan satu baris teratas `riwayat.csv`. Cocokkan nomor kolom dengan judul `Terjadi` dan `Diketahui`.
2. `grep '^B,'` memilih baris yang dimulai (`^`) dengan `B,`, yaitu kasus B. `|` meneruskannya ke `sort` untuk diurutkan. `-t,` berarti pemisah kolomnya koma. `-k2,2` memakai kolom 2 saja, yaitu kapan kejadian **terjadi**.
3. `grep` memilih kasus B yang sama. `sort -t, -k3,3` sekarang mengurutkan berdasarkan kolom 3 saja, yaitu kapan kejadian **diketahui**. Bandingkan kejadian paling atas dari kedua tampilan. Berkas asli tidak berubah.

</details>

**Kreasi:** siapkan cara meminta bantuan jika Nara justru tidak bisa masuk dan kontak petugas tersimpan di dalam akun. Pisahkan rencana ini dari laporan kejadian.

**Bukti praktik:**

```text
20.5
Kejadian pertama menurut Terjadi: ... | Menurut Diketahui: ...
Selisih waktu: ... menit | Bukti dari baris: ...
Keputusan
09.00: Saya ... karena ...
09.01: Saya ... karena ...
09.03: Saya ... karena ...
09.05: Saya ... karena ...

Rencana cadangan: ... | Setelah akses kembali: ...

Laporan
1. Pukul ... saya melihat catatan login pukul ... yang ...
2. Saya sudah ...
3. Mohon bantu ...
```

Sebelum mengecek, tandai keyakinanmu tentang urutan waktu dan tindakan dalam laporan: `yakin` atau `ragu`.

<details>
<summary>Jika hasil berbeda</summary>

Jika kedua urutan sama, cocokkan `-k2,2` dan `-k3,3` dengan judul kolom. Pastikan masing-masing dimulai dari kasus B dalam berkas asli. Jika jam terlihat seperti angka desimal, ingat bahwa `08.55` berarti pukul delapan lewat 55 menit. Hitung menit sampai 09.00 dulu, lalu tambahkan menit setelahnya.

</details>

<details>
<summary>Cek hasil lab tahap 5</summary>

**Contoh hasil** baris pertama jika diurutkan menurut `Terjadi`:

```text
B,08.55,09.03,Login perangkat baru,Berhasil
```

Urutan lengkap menurut `Diketahui`:

```text
B,09.00,09.00,Permintaan persetujuan masuk,Ditolak
B,09.01,09.01,Panggilan meminta kode,Ditutup tanpa memberi kode
B,08.55,09.03,Login perangkat baru,Berhasil
B,09.05,09.05,Pemeriksaan akses,Akun masih bisa dibuka
```

**Cara membaca:** cari baris login yang sama di kedua hasil. Baris itu berpindah dari urutan pertama ke ketiga. Isi dua kolom waktunya tetap. Dari 08.55 ke 09.00 ada 5 menit, lalu 3 menit sampai 09.03.

**Berhasil jika** tiap urutan memuat empat kejadian, selisih waktu login dan waktu diketahui adalah **8 menit**, dan laporan memisahkan fakta, tindakan selesai, serta bantuan yang diminta.

**Keputusan berdasarkan waktu diketahui:**

- **09.00:** saya tolak persetujuan karena saya tidak sedang login.
- **09.01:** saya akhiri panggilan tanpa memberi kode karena identitas penelepon belum pasti dan kode harus tetap pribadi.
- **09.03:** saya catat login asing pukul 08.55 dan segera melapor lewat kontak resmi sekolah. Kejadian itu lebih awal daripada permintaan yang baru ditolak. Menolaknya tidak membatalkan aktivitas sebelumnya.
- **09.05:** saya gunakan jalur pengamanan akun selagi akses masih ada. Dari perangkat tepercaya, ikuti prosedur sekolah untuk mengganti sandi, mengeluarkan perangkat asing, serta memeriksa verifikasi tambahan dan alamat pemulihan. Minta bantuan petugas bila izin akun dibatasi.

**Kreasi:** jika akses hilang, gunakan fitur pemulihan resmi atau datangi petugas di kantor sekolah. Cara ini tidak bergantung pada kontak di akun yang terkunci. Setelah akses kembali, pastikan alamat pemulihan masih milik Nara. Jika berubah, segera minta bantuan untuk memperbaikinya.

**Praktik:** contoh laporan berdasarkan kejadian pada tabel:

> Pukul 09.03 saya melihat catatan login pukul 08.55 dari perangkat yang tidak saya kenali. Saya sudah menolak permintaan login pukul 09.00, mengakhiri telepon tanpa memberikan kode, dan memeriksa riwayat akun. Mohon bantu amankan akun serta periksa apakah ada perubahan pada metode pemulihan.

Laporan menyebut apa yang tercatat tanpa menyatakan bahwa penelepon adalah orang yang masuk. Hubungan keduanya belum terbukti.

Jika masih bingung membedakan permintaan dan hasil login, ulangi [verifikasi](../minggu-1/04-verifikasi-dan-passkey.md) atau [membaca catatan aktivitas](./18-catatan-aktivitas.md).

</details>

**Tantangan mandiri:** bayangkan sekarang baru pukul 09.02. Salin ke catatanmu hanya baris dengan waktu `Diketahui` paling lambat 09.02. Tulis satu kalimat laporan berdasarkan baris itu. Lalu baca baris 09.03 dan tulis satu kalimat pembaruan. Jangan menebak identitas penelepon.

<details>
<summary>Cek tantangan mandiri</summary>

**09.02:** "Saya sudah menolak permintaan masuk yang tidak saya buat dan menutup telepon tanpa memberikan kode."

**09.03:** "Saya baru melihat catatan bahwa login dari perangkat yang tidak saya kenali berhasil pukul 08.55."

Kejadian 08.55 belum bisa dimasukkan ke laporan 09.02 berdasarkan bukti yang Nara miliki saat itu. Nara tetap boleh meminta bantuan segera setelah melihat permintaan yang tidak dikenali.

</details>

</details>

<details name="sesi-20">
<summary>Buka tahap 6 setelah membahas tahap 5</summary>

## 6. Metakognisi: bagian mana dari laporanmu yang paling kuat?

Bandingkan laporan awalmu dengan urutan kejadian. Periksa kapan login terjadi, kapan Nara mengetahuinya, dan tindakan apa yang benar-benar sudah selesai. Di bagian mana rasa yakinmu sesuai dengan bukti? Pilih satu kebiasaan berpikir untuk dipakai lagi.

**Jawab dulu:** `20.6 | Tadi saya ... | Bukti dalam cerita: ... | Yang saya pertahankan atau perbaiki: ... | Kebiasaan saya: ...`

<details>
<summary>Contoh refleksi tahap 6</summary>

"Saya yakin soal jam 08.55 dan 09.03 karena sudah menulis dua kolom waktu. Namun saya melaporkan penggantian sandi seolah sudah dilakukan. Saya akan membedakan tindakan yang selesai dari yang baru direncanakan."

</details>

</details>

<details name="sesi-20">
<summary>Buka tahap 7 setelah menjawab tahap 6</summary>

## 7. Self-Management: tentukan latihanmu setelah sesi 20

Pilih satu bagian yang masih membuatmu ragu dari 20 sesi. Tentukan kapan kamu akan mencobanya lagi tanpa pembahasan, apa tanda berhasilnya, dan versi lebih singkat jika terhambat. Setelah mencoba, catat bukti dan tingkat bantuan: dibimbing, pakai petunjuk, atau mandiri.

**Rencanaku:** `20.7 | Sesi pilihan: ... | Kapan: ... | Target: ... | Jika ... saya ... | Hasil nanti: ...`

<details>
<summary>Contoh rencana tahap 7</summary>

"Sabtu pagi saya ulang sesi 20. Targetnya laporan tiga kalimat yang membedakan waktu kejadian, waktu diketahui, dan tindakan yang sudah selesai. Jika hanya punya satu menit, saya tulis kalimat tentang dua waktu dulu."

Saat kembali, catat hasil yang sebenarnya. Contoh: "Sebagian. Dua waktu sudah tepat, tetapi saya belum menulis bantuan yang diperlukan. Besok saya latih kalimat terakhir."

</details>

</details>

Rujukan: [R27 - Google, pemulihan akun](https://support.google.com/accounts/answer/6294825?hl=id) | [R35 - NIST, penanganan insiden](https://csrc.nist.gov/pubs/sp/800/61/r3/final).

[Sebelumnya](./19-cadangan-dan-pemulihan.md) | [Daftar sesi](../README.md) | [Catat progres di Excel](../Roadmap-Cybersecurity-Dasar.xlsx)
