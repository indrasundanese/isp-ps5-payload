# Indra Sundanese Patch - PS5 Payload

Payload untuk memasang patch terjemahan **Bahasa Indonesia** pada game PS4 yang dimainkan di PS5. Semua diatur lewat halaman di browser PS5, dan file game asli tidak diubah.

## [⬇ Unduh versi terbaru](https://github.com/indrasundanese/isp-ps5-payload/releases/latest/download/ispps5payload.elf)

Riwayat perubahan ada di halaman [Releases](https://github.com/indrasundanese/isp-ps5-payload/releases).

## Game yang didukung

| Game | Title ID | Versi game | Patch |
|---|---|---|---|
| Gintama Rumble | CUSA08278 | 01.01 | Gratis |
| Red Dead Redemption 2 | CUSA08519 | 01.32 | Gratis (sebagian teks) / Berbayar (penuh) |

Title ID dan versi game harus sama persis.

## Yang dibutuhkan

- PS5 yang sudah jailbreak, dengan kstuff aktif. Baru diuji di firmware **14.42**; firmware lain belum diuji.
- Payload Manager atau cara lain untuk menjalankan file `.elf`.
- Game PS4 yang didukung sudah terpasang di PS5.
- Koneksi internet, juga selama bermain.

## Cara memasang

1. Unduh `ispps5payload.elf` dari tautan di atas, lalu masukkan ke Payload Manager di PS5.
2. Tutup semua game, lalu jalankan payload.
3. Browser PS5 terbuka sendiri ke halaman **Indra Sundanese Patch**.
4. Tekan **Minta izin** pada game yang diinginkan, lalu tunggu persetujuan admin.
5. Setelah disetujui, tekan **Pasang / Perbarui** dan tunggu sampai selesai.
6. Buka game seperti biasa.

**Khusus Red Dead Redemption 2:** buka game sekali untuk menyiapkan patch, tunggu notifikasi siap, tutup, lalu buka lagi.

Payload perlu dijalankan lagi setiap kali PS5 selesai di-restart.

## Cara update payload

Jika ada versi baru, notifikasi muncul di PS5 dan di halaman patch. Unduh file terbaru dari tautan di atas, timpa file lama di Payload Manager, lalu jalankan. Izin dan patch yang sudah terpasang tetap tersimpan.

Jika muncul tulisan **Payload DIBLOKIR (usang)**, versi itu tidak bisa lagi memasang atau menjalankan patch. Game tetap bisa dibuka dalam bahasa aslinya sampai payload diperbarui.

## Masalah umum

| Masalah | Solusi |
|---|---|
| Browser tidak terbuka sendiri | Buka browser PS5, ketik `http://IP_PS5:8731` |
| Menunggu persetujuan admin | Kirim Console ID yang tampil di halaman ke admin |
| Versi game tidak didukung | Samakan versi game dengan tabel di atas |
| Tidak terhubung ke server | Periksa internet dan pengaturan DNS PS5 |
| Masalah lain | Kirim file `/data/IndraSundanese/rilis1_log.txt` ke admin |

## Perlu diketahui

- Izin dan patch terikat ke satu konsol, jadi tidak bisa disalin ke PS5 lain.
- Izin diperiksa ke server saat payload berjalan dan setiap 30 menit selama bermain.
- Payload mengirim **Console ID** ke server untuk memeriksa izin. Server juga mencatat alamat IP. Jangan bagikan Console ID di tempat umum.
- Repo ini tidak berisi game atau file game. Gunakan game milikmu sendiri.
- Gunakan dengan risiko sendiri. Jangan dipakai untuk Red Dead Online.
- Proyek ini tidak berafiliasi dengan Sony, Rockstar Games, atau Bandai Namco.

## Dukungan

- Website: [www.indrasundanese.com](https://www.indrasundanese.com)
- Discord: [discord.indrasundanese.com](https://discord.indrasundanese.com)
- WhatsApp KEY: 085890801606

## Kredit

- Patch dan payload: [@IndraSundanese](https://www.indrasundanese.com), Fans Translation Supreme
- [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) oleh John Törnblom dan kontributor (GPLv3+)
- [Monocypher](https://monocypher.org) oleh Loup Vaillant (BSD-2-Clause / CC0)
