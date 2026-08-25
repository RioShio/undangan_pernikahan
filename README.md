# Undangan Pernikahan — Sui & Sia (Versi Mobile-First)

Ini adalah versi **mobile-first** (belum ada penyesuaian khusus desktop besar).
Semua sudah jalan di satu file `index.html` — tinggal dibuka di browser atau di-upload ke hosting statis (Netlify, Vercel, GitHub Pages, dst).

## Cara pakai

1. **Ganti foto**
   Taruh foto kamu di folder `assets/images/` dengan nama:
   - `cover-bg.jpg` — background halaman pembuka
   - `hero.jpg` — foto besar di Hero section
   - `gallery-1.jpg` s/d `gallery-6.jpg` — galeri
   - `closing-bg.jpg` — background penutup

   Kalau foto belum ada, sectionnya tetap tampil rapi pakai gradient warna (fallback), jadi nggak akan "gambar rusak".

2. **Ganti musik**
   Taruh file mp3 di `assets/audio/wedding-theme.mp3` (nama file harus sama, atau ubah path-nya di `<source>` dalam `index.html`).

3. **Ganti data acara**
   Cari section `id="details"` di `index.html`, ubah tanggal/jam/lokasi. Juga ubah `WEDDING_DATE` di bagian `<script>` (Countdown) supaya countdown sinkron dengan tanggal akad.

4. **Ganti link Google Maps**
   Cari `href="https://maps.google.com"` (ada 2, untuk Akad & Resepsi), ganti dengan link lokasi asli.

5. **Ganti nomor rekening**
   Cari `id="rekNumber"` di section Wedding Gift.

## Catatan teknis

- Dibangun dengan Tailwind CSS (via CDN) + vanilla JS, tanpa build step — tinggal buka `index.html`.
- Font: Cormorant Garamond (nama), Playfair Display (heading), Jost (body).
- RSVP: hanya menampilkan feedback visual (tidak tersimpan ke server).
- Guest Book / Wishes: tersimpan di `localStorage` browser tamu — ucapan tidak sinkron antar device (perlu backend kalau mau sinkron).
- Musik tidak autoplay volume tinggi; user harus tap "Open Invitation" atau tombol musik dulu (mengikuti kebijakan browser modern).

## Selanjutnya

Ini baru versi mobile. Setelah kamu review dan oke, aku akan lanjutkan penyesuaian **desktop** (whitespace lebih luas, hero cinematic, gallery editorial, ornamen lebih banyak) sesuai concept brief.
