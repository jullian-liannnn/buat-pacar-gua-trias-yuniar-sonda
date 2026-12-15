# Terima Kasih, Sayang 💌

Website hadiah: amplop, surat, 10 hal yang kusuka dari kamu, galeri foto, dan musik latar.

## Isi folder

| File / folder | Fungsi |
|---|---|
| `index.html` | Seluruh tampilan dan kode (nama, surat, dan 10 alasan bisa diedit di blok `CONFIG`) |
| `foto/` | 15 foto (`01.jpg` sampai `15.jpg`) |
| `lagu/thinking-out-loud.mp3` | Musik latar yang berulang terus |
| `.nojekyll` | Agar GitHub Pages menyajikan file apa adanya |

## Cara memasang di GitHub Pages

1. Buka https://github.com/new, beri nama repository (misalnya `terima-kasih-sayang`), lalu **Create repository**.
2. Di halaman repository, tekan **uploading an existing file**.
3. Seret **isi** folder ini (bukan zip-nya): `index.html`, `.nojekyll`, `README.md`, folder `foto`, dan folder `lagu`. Tunggu semua selesai diunggah, lalu **Commit changes**.
4. Buka **Settings > Pages**. Pada *Build and deployment*, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1 sampai 2 menit. Alamatnya: `https://USERNAME.github.io/NAMA-REPOSITORY/`

Kirim alamat itu ke pasanganmu. Dibuka dari HP juga bisa.

## Penting: privasi

- Repository **Public** bisa dilihat siapa saja yang tahu alamatnya, termasuk foto dan file lagunya.
- GitHub Pages dari repository **Private** hanya tersedia di paket berbayar GitHub. Di akun gratis, Pages membutuhkan repository Public.
- Kalau tidak ingin foto atau lagu terbuka untuk umum, jangan unggah ke repository Public. Alternatifnya, kirim file zip ini langsung ke pasanganmu dan buka `index.html` di perangkatnya.

## Mengubah isi

Buka `index.html` (di GitHub: ikon pensil), lalu cari `const CONFIG` di bagian atas script. Di sana ada:

- `dari` dan `untuk`: nama panggilan kamu dan pasanganmu
- `tanggal`: tanggal jadian, contoh `"2025-02-14"`, untuk penghitung hari bersama
- `surat`: isi surat
- `top10`: 10 alasan beserta foto tiap kartu (urut dari nomor 10 sampai 1)
- `galeri`: foto di bagian "Momen Kita"
- `lagu`: lokasi file musik (kosongkan `""` jika tidak mau musik)

## Memakai domain sendiri (opsional)

Di **Settings > Pages > Custom domain**, isi domainmu lalu atur DNS di penyedia domain.
