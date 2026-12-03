# alief-pipingpro-update

Pembaruan otomatis ALIEF PIPING PRO (PT. Alief Energy Utama).

| File | Isi |
|---|---|
| `alief_pipingpro_update.json` | Berkas pemberitahuan update bertanda tangan digital (Ed25519): versi, catatan rilis, ukuran dan SHA-256 paket |
| `app-x.y.z.zip` | Paket update (kode program, panduan, contoh) untuk PC yang sudah terpasang ALIEF PIPING PRO |

Program memeriksa berkas json ini saat dibuka dan setiap 6 jam. Paket hanya dipakai bila tanda tangan sah, ukuran dan SHA-256 cocok dan versinya lebih baru. Lisensi, pengaturan dan proyek tidak berubah.

Jangan mengubah isi atau nama file di repo ini secara manual: satu karakter berubah membuat tanda tangan tidak sah dan update ditolak. Untuk PC baru gunakan installer lengkap `ALIEF_PIPINGPRO_Setup_x.y.z.exe`.
