# Belajar Keamanan Siber dari Dasar (2026)

Dalam **20 sesi selama 4 minggu**, kamu berlatih melindungi akun, perangkat, dan data. Materi berbahasa Indonesia ini ditujukan untuk pemula. Semua kasus menggunakan data rekaan.

Di sesi pertama, kamu membandingkan dua berkas rapor Nara. Keduanya bisa dibuka dan ukurannya sama. Bagaimana kamu membuktikan apakah nilainya juga sama? Di sesi terakhir, Nara melihat catatan masuk ke akun yang tidak ia kenali. Kamu mengurutkan kejadiannya dan menulis laporan singkat berdasarkan bukti.

[Materi 00](./00-persiapan-lab.md) | [Mulai sesi 01](./minggu-1/01-risiko-dan-cia.md) | [Daftar 20 sesi](#daftar-sesi) | [Roadmap dan progres (Excel)](./Roadmap-Cybersecurity-Dasar.xlsx)

## Siapkan lab

Kamu perlu satu laptop yang sudah bisa menjalankan **Kali Linux di VirtualBox**. VirtualBox menjalankan Kali seperti komputer kedua di dalam jendela Windows. Baca materi di GitHub atau VS Code. Untuk praktik, ketik perintah di **terminal Kali** sebagai pengguna biasa, bukan di PowerShell Windows.

Sudah menyalin bahan ke Kali? Langsung ke [Cek salinan](./00-persiapan-lab.md#cek-salinan). Kalau ada kendala, buka [cara membaca terminal](./00-persiapan-lab.md#membaca-terminal-kali) atau [arti pesan kesalahan](./00-persiapan-lab.md#jika-perintah-bermasalah).

1. **Unduh materi.** Di halaman repositori GitHub, pilih **Code > Download ZIP**, lalu ekstrak arsipnya. Lewati langkah ini jika kamu sudah punya salinan repositori.
2. **Salin bahan sekali saja.** Ikuti [Materi 00](./00-persiapan-lab.md#salin-folder) untuk menyalin seluruh folder [bahan-lab](./bahan-lab/) ke Home (folder pribadimu di Kali). Kamu bisa menyalinnya langsung atau lewat CD virtual [Lab-Basic-Kali.iso](./Lab-Basic-Kali.iso). ISO ini hanya berisi bahan latihan, bukan pemasang Kali Linux.
3. **[Periksa salinan lokal](./00-persiapan-lab.md#cek-salinan).** Pastikan 13 berkas tersedia, kedua versi `jadwal.txt` tetap di folder terpisah, dan `rapor.txt` bisa dibaca setelah CD dilepas. Materi 00 tidak termasuk dalam 20 sesi.
4. **[Buka sesi 01](./minggu-1/01-risiko-dan-cia.md).** Setiap kali mulai berlatih, buka `bahan-lab` di disk Kali, klik kanan area kosong, lalu pilih **Open Terminal Here**.

Simpan hasil latihan di folder kerja baru di Home sesuai petunjuk sesi. Biarkan bahan asli tetap utuh. Kamu tidak perlu memakai `sudo` (biasanya untuk menjalankan perintah dengan hak administrator), membuka akun asli, atau menguji jaringan.

**Cara membaca perintah Linux:** baca penjelasan tepat di bawah kotak perintah sebelum menekan Enter. Jika ada beberapa baris, nomor penjelasan mengikuti urutannya. Jalankan satu baris setiap kali di terminal yang sama. Mulai minggu kedua, perintah dan penjelasannya ada di bagian **Petunjuk**.

<details>
<summary>Alat yang diperlukan dan cara membaca perintah</summary>

| Sesi | Alat | Kegunaan |
| --- | --- | --- |
| 00 | [Thunar dan terminal Kali](./00-persiapan-lab.md#cek-salinan) | Membuka folder, memeriksa lokasi dan membaca berkas. |
| 02 | [Editor teks](./minggu-1/02-phishing.md) | Menulis catatan dan membukanya kembali tanpa mengubah bahan. |
| 08 | [Firefox](./minggu-2/08-izin-aplikasi.md) | Melihat pilihan izin situs tanpa mengubahnya. |
| 09 dan 11 | [Wireshark](./minggu-2/09-ip-dns-dan-router.md) | Membaca [rekaman latihan](./bahan-lab/kelas.pcapng) lewat **File > Open**. Tidak perlu merekam jaringan. |
| Kapan saja | VS Code dan aplikasi spreadsheet di Windows | Membaca materi dan mencatat progres. Keduanya tidak perlu dipasang di Kali. |

Setelah materi dan aplikasi tersedia di laptop, kamu bisa mengerjakan lab tanpa koneksi internet.

- Baca `head -n 1 rapor.txt` seperti kalimat: **tampilkan dari atas** (`head`), **sebanyak satu baris** (`-n 1`), **dari berkas ini** (`rapor.txt`). Opsi seperti `-n` bisa berbeda arti di perintah lain.
- `lab=$(mktemp -d "$HOME/nara01-XXXXXX")` membuat folder kerja. `mktemp` memilih nama yang belum dipakai, `-d` meminta folder, `$HOME` menunjuk ke Home dan `XXXXXX` diganti enam karakter acak. Nomor sesi menentukan awalan nama.
- `$(...)` mengambil hasil perintah di dalam kurung. `lab=` menyimpan hasil itu, yaitu alamat folder. `echo "$lab"` menampilkan alamat tersebut. Saat terminal ditutup, nama pengingat `lab` hilang, tetapi foldernya tetap ada.
- Tanda petik ganda pada `"$lab"` menjaga alamat tetap satu bagian meski ada spasi. Petik tunggal pada `'PK-07'` meneruskan teks apa adanya ke perintah.
- `>` menulis hasil ke berkas dan bisa menimpa isi lama. Gunakan hanya nama keluaran yang diberikan di folder kerja baru. `|` di antara dua perintah meneruskan hasil perintah kiri ke perintah kanan.
- Tabel CSV latihan memakai koma untuk memisahkan kolom. Isinya sengaja sederhana, tanpa koma di dalam nilai. Cara potong kolom di lab tidak cocok untuk semua CSV.
- Kalau pembuatan folder gagal, **berhenti sebelum menulis apa pun**. Jika terminal tertutup, buka lagi dari `bahan-lab` dan ulangi pembuatan folder kerja. Jangan menebak alamat `$lab`.

</details>

<details>
<summary>Perlukah snapshot VirtualBox?</summary>

Tidak perlu. *Snapshot* adalah rekaman keadaan mesin virtual pada satu waktu. Memulihkannya dapat menghilangkan pekerjaan yang lebih baru. Untuk mengulang lab, buat folder kerja baru.

[R41 - Oracle VirtualBox, CD virtual dan snapshot](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/working-with-vms.html)

</details>

## Cara mengikuti satu sesi

Untuk sesi **20 menit**, sisihkan 3 menit untuk tahap 1-3, 1 menit untuk latihan ingatan, 14 menit untuk praktik, dan 2 menit untuk refleksi serta rencana. Sesuaikan waktunya. Kalau perlu berhenti, catat kode terakhir. Misalnya, `01.3` berarti sesi 01, tahap 3.

### Belajar mandiri

Buka materi di GitHub atau pilih berkas `.md` dari panel **Explorer** di VS Code. Tekan **Ctrl+Shift+V** untuk membuka **Markdown Preview** (tampilan baca). Klik judul berpanah untuk membuka atau menutup petunjuk. Tulis jawaban di catatan terpisah karena pratinjau tidak menyimpan isian.

| Tahap | Yang kamu lakukan |
| --- | --- |
| 1. Analogi | Hubungkan topik dengan hal yang sudah kamu kenal. |
| 2. Pindai cepat | Baca inti materi, lalu cocokkan satu petunjuk dengan istilah yang tepat. |
| 3. Temukan pola | Simpulkan aturan dari contoh sebelum membuka pembahasan. Buka **Pendalaman opsional** jika butuh contoh lain. |
| 4. Tantangan ingatan | Tutup bagian 1-3. Gabungkan 2-3 konsep untuk menjawab soal tanpa melihat catatan. |
| 5. Lab praktik | Kerjakan di Kali. Isi **Bukti praktik**, tandai `yakin` atau `ragu`, lalu buka **Cek hasil lab**. Coba **Tantangan mandiri** dengan kasus yang sedikit berbeda. |
| 6. Metakognisi | Bandingkan dugaan awal dengan hasilnya. Sebutkan bukti yang kamu pakai atau lewatkan. |
| 7. Manajemen diri | Pilih latihan berikutnya, tentukan waktunya, dan siapkan cara lain jika terhambat. Saat kembali, isi **Hasil nanti**. |

Hanya tahap 2 yang melatih kecepatan. Saat mengambil keputusan keamanan, luangkan waktu untuk memeriksa bukti.

### Cara berpikir saat praktik

1. **Amati dan duga.** Sebutkan yang sudah terlihat, lalu tebak hasilnya sebelum mencoba.
2. **Uji dan catat bukti.** Jalankan satu langkah. Catat angka, baris, atau perubahan yang benar-benar muncul. Kalau tersendat, buka **Jika hasil berbeda** tanpa membuka jawaban.
3. **Simpulkan dan evaluasi.** Tulis `Buktinya ... | Jadi ... | Yang belum bisa dipastikan ...`. Bandingkan dengan dugaan awal. Kalau keliru, cari petunjuk yang terlewat.

Misalnya, ikon gembok terlihat pada CD. Kamu menduga berkasnya tidak bisa dibaca. Jika baris pertama ternyata tampil, kamu punya bukti bahwa berkas itu bisa dibaca. Kamu belum menguji apakah isinya bisa diubah.

Contoh tampilan di **Cek hasil lab tahap 5** hanya untuk dibandingkan, bukan untuk diketik. Tutup contoh itu sebelum mengerjakan variasinya. Catat `Mandiri | Saya mencoba ... | Hasilnya ... | Kesimpulan saya ...`, lalu buka **Cek tantangan mandiri**. Variasi ini bagian dari waktu praktik, bukan sesi baru.

<details>
<summary>Contoh membedakan tahap 6 dan 7</summary>

Dua kali Nara lupa membawa buku saat berkemas pagi hari. Ketika berkemas malam sebelumnya, bukunya terbawa.

- **Menemukan pola:** "Mungkin saya lebih mudah mengingat buku kalau menyiapkan tas malam hari."
- **Metakognisi:** "Tadi saya yakin ingatan saya buruk. Saya melewatkan petunjuk bahwa dua kali itu saya sedang terburu-buru. Saya mau cek apakah waktu berkemas berpengaruh."
- **Self-Management:** "Setelah makan malam, saya akan menyiapkan tas selama dua menit. Kalau sudah mengantuk, saya masukkan buku yang wajib dibawa dulu. Besok saya cek apakah bukunya terbawa."

</details>

### Belajar dengan pendamping lewat chat

Sertakan README dan materi sesi yang ingin kamu pelajari. Minta pendamping membahas tahap 1-3 bersama, menunggu simpulanmu, lalu memandu tahap 4 sampai 7 satu per satu.

Saat praktik, pendamping mengenalkan aplikasi saat pertama dipakai, lalu memberi **satu langkah setiap kali**. Sebelum kamu menjalankan perintah Linux, pendamping menjelaskan arti nama perintah, fungsi opsi dan tanda, berkas yang dibaca atau diubah, serta cara membaca hasilnya. Pendamping meminta dugaanmu dan menunggu hasil dari Kali sebelum melanjutkan.

Jika hasil berbeda, bahas satu kemungkinan berdasarkan pesan yang muncul. Jangan langsung membuka pembahasan. Setelah lab utama, pendamping memberi kasus mandiri tanpa solusi dan menunggu jawabanmu sebelum refleksi.

Contoh pesan berikut dikirim **di chat, bukan di terminal**:

- `Mulai 00` untuk menyiapkan bahan atau `Mulai 01` jika lab sudah siap.
- `Petunjuk 01.3` untuk meminta satu petunjuk tanpa membuka jawaban.
- `Lanjut 01.4` untuk melanjutkan dari tahap 4.
- `01.5 | Langkah 2 | Yang muncul: ... | Dugaan saya: ...` untuk membahas hasil praktik.

Saat meminta bantuan, kirim hanya hasil dari data rekaan atau pesan kesalahan yang sudah disamarkan. Jangan kirim sandi, kode verifikasi, data akun, alamat jaringan asli, jalur pribadi, atau tangkapan layar pengaturanmu.

## Daftar sesi

### Minggu 1 - Akun dan risiko

Ikuti contoh perintah satu per satu. Sebelum menekan Enter, coba tebak hasilnya.

- [01. Risiko dan tiga tujuan keamanan](./minggu-1/01-risiko-dan-cia.md) - bandingkan ukuran, isi dan sidik jari digital dua rapor di Kali.
- [02. Phishing](./minggu-1/02-phishing.md) - cocokkan tagihan dengan arsip pameran.
- [03. Sandi unik](./minggu-1/03-sandi-unik.md) - kelompokkan label rekaan di terminal dan hilangkan pengulangan.
- [04. Verifikasi dan passkey](./minggu-1/04-verifikasi-dan-passkey.md) - bedakan opsi yang ditawarkan dari metode yang sudah teruji.
- [05. Login dan hak akses](./minggu-1/05-login-dan-izin.md) - buat berkas penerima tanpa kolom nilai atau saran.

### Minggu 2 - Perangkat dan jaringan

Baca tujuan latihan dan nama alatnya. Coba kerjakan dulu sebelum membuka petunjuk.

- [06. Berkas dan izin di Kali](./minggu-2/06-windows-dan-linux.md) - pilih jadwal resmi dan uji izin tulis pada salinan.
- [07. Malware dan pembaruan](./minggu-2/07-malware-dan-pembaruan.md) - cek versi paket lokal dan nilai dua laporan rekaan.
- [08. Izin aplikasi](./minggu-2/08-izin-aplikasi.md) - cocokkan kebutuhan fitur dengan izin di tabel dan Firefox.
- [09. IP, DNS, dan router](./minggu-2/09-ip-dns-dan-router.md) - buka rekaman di Wireshark, bedakan pencarian alamat dan awal koneksi.
- [10. Wi-Fi dan perangkat pintar](./minggu-2/10-wifi-dan-iot.md) - pisahkan daftar perangkat tamu dan privat.

### Minggu 3 - Web dan data

Pilih alat yang sesuai dan tunjukkan bukti yang mendukung kesimpulanmu.

- [11. Cara kerja web dan HTTPS](./minggu-3/11-web-dan-https.md) - amati awal TLS di Wireshark dan bandingkan dua alamat dari log terpisah.
- [12. Cookie dan sesi](./minggu-3/12-cookie-dan-sesi.md) - uji model keluar dari dua layanan rekaan di Kali.
- [13. Risiko web menurut OWASP](./minggu-3/13-risiko-web-owasp.md) - hitung saran tanpa menampilkan identitas.
- [14. Enkripsi dan hash](./minggu-3/14-enkripsi-dan-hash.md) - hitung SHA-256 sebelum dan sesudah mengubah satu angka.
- [15. Berbagi di cloud](./minggu-3/15-berbagi-di-cloud.md) - pisahkan dokumen pengunjung dari catatan panitia.

### Minggu 4 - AI dan penanganan insiden

Kerjakan kasus secara mandiri. Bedakan hal yang bisa kamu buktikan dari hal yang masih berupa dugaan.

- [16. AI dan privasi](./minggu-4/16-ai-dan-privasi.md) - hapus identitas dari draf lokal lalu periksa hasilnya.
- [17. DoS dan DDoS](./minggu-4/17-dos-dan-ddos.md) - temukan waktu gangguan dari catatan rekaan.
- [18. Catatan aktivitas](./minggu-4/18-catatan-aktivitas.md) - urutkan log dan tandai dua kejadian asing.
- [19. Cadangan dan pemulihan](./minggu-4/19-cadangan-dan-pemulihan.md) - pulihkan berkas ke folder baru dan cocokkan hash.
- [20. Simulasi insiden](./minggu-4/20-simulasi-insiden.md) - susun dua urutan waktu dan laporan tiga kalimat.

## Progres dan sumber

Buka [Roadmap-Cybersecurity-Dasar.xlsx](./Roadmap-Cybersecurity-Dasar.xlsx) di aplikasi tabel seperti Excel di Windows. Pilih tab **Roadmap** di bawah, cari baris nomor sesi, lalu ubah hanya kolom **Status** dan simpan. Angka progres di atas menghitung sesi berstatus **Selesai**. Materi 00 tidak dihitung.

- **Belum** jika sesi belum dimulai.
- **Belajar** jika kamu baru membaca atau berhenti di tengah sesi.
- **Ulangi** jika hasil praktik belum sesuai.
- **Selesai** jika kamu sudah menjalankan lab, memeriksa bukti, menjelaskan alasannya, serta menulis refleksi dan rencana.

Catat `dibimbing`, `pakai petunjuk`, atau `mandiri` pada hasil tahap 7. Saat mengulang, periksa apakah kamu bisa memperoleh bukti yang sama dengan bantuan lebih sedikit.

Lembar **Rujukan** memuat 52 sumber yang dipilih hingga 17 Desember 2026. `R01`-`R40` mencakup materi dasar, termasuk [NIST CSF 2.0](https://www.nist.gov/cyberframework), [pedoman identitas digital](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), [respons insiden](https://csrc.nist.gov/pubs/sp/800/61/r3/final), dan [OWASP Top 10:2025](https://top10.owasp.org/2025/). Gunakan `R41`-`R52` untuk panduan VirtualBox, Linux, Firefox, Wireshark, jaringan, dan hash. Urutan sesi ini disusun untuk pemula dan tidak mengikuti silabus resmi satu lembaga.
