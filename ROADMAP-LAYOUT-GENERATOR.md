# Roadmap — Gift Layout Generator

Halaman web untuk menyusun gift TikTok LIVE menjadi layout PNG (vertikal/horizontal, grid bebas, background transparan). Target pengguna: streamer yang memakai Xyra Streamer Hub.

- **File:** `docs/layout.html` (satu file, CSS dan JS inline, memakai `./gifts.json` dan `./style.css` dari situs yang sama)
- **Dibuat:** 2026-12-13
- **Status:** versi dasar (v1) selesai. Export PNG sudah dicoba pemilik proyek dan berhasil.
- **Preview lokal:** `npm run web` lalu buka `http://127.0.0.1:4321/layout.html` (jangan buka lewat `file:///`, `gifts.json` akan diblokir browser).

---

## Keputusan teknis (v1)

- Situs tetap **statis murni**, tanpa backend. Semua proses di browser lewat `<canvas>`.
- Gambar gift diambil langsung dari CDN TikTok (`p16-webcast.tiktokcdn.com`, semua 793 gift satu host). Header respons yang dicek mengirim `Access-Control-Allow-Origin: *`, jadi canvas tidak "kotor" dan bisa diekspor. Gambar wajib dimuat dengan `crossOrigin = "anonymous"` (diset **sebelum** `src`) dan `referrerPolicy = "no-referrer"`, termasuk thumbnail di pemilih gift.
- Ukuran asli ikon gift sekitar 168×168 px, jadi ikon yang digedein banget akan terlihat lembut/pecah.
- Kanvas ekspor dibuat terpisah dari kanvas pratinjau. Slot kosong dan kotak putus-putus hanya muncul di pratinjau, tidak ikut ke PNG.
- Setelan disimpan di `localStorage` kunci `gift-db:layout` (grid, warna, teks, id gift per slot). Gambar tidak disimpan, hanya id gift.
- Mengikuti aturan `AGENTS.md`: classic script (bukan module), tanpa `?.`, `??`, `replaceChildren`, atau CSS `aspect-ratio`. Sintaks sudah dicek dengan `node --check`.

## Fitur v1 (selesai)

- [x] Orientasi: vertikal 1080×1920, horizontal 1920×1080, kotak 1080×1080
- [x] Grid kolom 1–6 × baris 1–6
- [x] Posisi ikon: kiri atau atas tulisan
- [x] Background selalu transparan
- [x] Badge jumlah coin (opsional)
- [x] Pemilih gift (cari nama/ID, muat 60 per halaman, kosongkan slot)
- [x] Tulisan per slot, opsi tampilkan nama gift, judul opsional
- [x] Warna teks, ukuran ikon, ukuran teks, jarak antar slot; garis tepi teks otomatis
- [x] Teks otomatis dikecilkan agar muat di slot
- [x] Unduh PNG + fallback gambar untuk tekan-lama di HP
- [x] Setelan tersimpan otomatis, tombol Atur ulang

## Belum dites / diketahui

- [ ] Tampilan editor dan export di HP (banyak streamer kemungkinan pakai HP)
- [ ] WebView/browser HP lama (tombol unduh bisa tidak jalan, fallback tekan-lama sudah disiapkan)
- [ ] Teks sangat panjang di slot sempit bisa mengecil berlebihan
- [ ] Katalog gift berbeda per akun/region dan bisa berubah. Id yang tersimpan di slot bisa tidak ketemu setelah katalog di-refresh (slot tampil kosong).
- [ ] Halaman belum ada di navbar situs mana pun

## Usulan pengembangan (belum diputuskan)

**Fase 2 — kenyamanan**
- Template siap pakai (termasuk background), pengganti pengaturan warna background
- Tukar/geser urutan slot (tombol naik/turun atau drag)
- Duplikat tulisan ke slot lain, atau isi massal
- Kotak/panel semi-transparan di belakang tiap slot
- Ukuran kanvas bebas (ketik lebar × tinggi)
- Simpan beberapa preset layout
- Bagikan layout lewat link (data di URL hash)

**Fase 3 — kustomisasi lebih dalam**
- Gaya per slot (warna, ukuran teks)
- Pilihan font
- Teks dua bagian per slot (judul + detail)
- Unggah gambar sendiri untuk slot
- Ekspor skala 2×

**Fase 4 — integrasi**
- Tambah menu di navbar Xyra Streamer Hub dan Katalog Gift (kedua situs harus sama)
- Tombol "Tambah ke layout" langsung dari kartu di Katalog Gift
- Tautan dari panduan/FAQ ("Cara Pakai")

## Rencana: menu navbar (belum dikerjakan, dicatat 2026-12-13)

**Masalah:** di HP (lebar ≤ 600px) navbar web utama berupa satu baris yang digeser ke samping dengan scrollbar disembunyikan, jadi menu di ujung tidak kelihatan dan orang bingung.

**Rencana:**
1. Di HP, ganti deretan menu dengan tombol ☰ yang membuka daftar semua menu. Di PC tetap deretan.
2. Tambah menu "Layout Gift" di sebelah "Katalog Gift".
3. Menyusul: dua kartu di Home, "Katalog Gift" dan "Layout Gift".

**Lokasi yang diubah (navbar harus sama):**
- `..\website\docs\`: `index.html`, `cara-pakai/`, `download/`, `faq/`, `changelog/`, dan `assets/style.css`
- `gift-db\docs\`: `index.html`, `layout.html`, `style.css` (naikkan `?v=` di kedua halaman)

**Urutan:** push halaman layout dulu dan tes di HP, baru pasang menu. Cek lokal dengan Ctrl+Shift+M sebelum push.

## Checklist sebelum rilis publik

1. Tes di HP (Chrome dan Safari) dan di PC: pilih gift, isi tulisan, unduh PNG, buka PNG di OBS.
2. Tes grid ekstrem (1×1 dan 6×6) serta ketiga orientasi.
3. Putuskan lokasi menu navbar, lalu samakan di kedua situs.
4. Bump `?v=` di `docs/index.html` kalau `style.css` atau `app.js` ikut berubah, dan di `docs/layout.html` kalau `style.css` berubah.
5. Commit `docs/layout.html`, push, tunggu build GitHub Pages ±10 menit, lalu tes di URL publik.
6. Catat di `AGENTS.md` (Status terakhir) dan `README.md` (bagian Website).

## Pertanyaan terbuka

- Halaman ini hidup di repo `gift-db` atau dipindah ke situs utama?
- Mau dibatasi 6×6, atau boleh lebih besar?
- Perlu pesan peringatan soal hak cipta ikon gift TikTok di halaman ini?
