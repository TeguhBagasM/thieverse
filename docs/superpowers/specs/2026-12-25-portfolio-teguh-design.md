# Portfolio Teguh (versi HTML/CSS/JS)

## Maksud
Membuat ulang portfolio pribadi agar recruiter/calon klien cepat tahu kemampuan, melihat project, lalu menghubungi. Versi statis ini dipakai sebelum pindah ke Next.js.

## Tujuan
- Satu halaman responsif (320 px ke atas) di `portfolio-teguh/`.
- Modern, warna solid: arang gelap + satu aksen lime, ada mode terang. Tanpa gradasi.
- Three.js untuk langit hero. Konsep A (lapisan stack) diganti atas permintaan pemilik dengan animasi SVG karakter sedang ngoding di bagian Skills.
- Urutan: Hero, About, Skills, Experience, Projects, Services, Contact.
- Project bisa difilter per teknologi, klik untuk detail.

## Bukan tujuan
Blog (cukup tautan ke thieverse.vercel.app/blog), backend/form kontak, proses build, mengubah aplikasi Next.js yang ada.

## Batasan
- HTML, CSS, JS (script biasa, bukan ES modules) tanpa build, supaya index.html bisa dibuka langsung dari disk. Three.js 0.160 dari CDN.
- Teks berbahasa Inggris, disalin dari situs sekarang.
- Folder berdiri sendiri: gambar dan CV disalin ke dalamnya.
- Konten di satu file `js/data.js` agar mudah dipindah ke Next.js.
- `prefers-reduced-motion` atau tanpa WebGL: gambar diam, konten tetap lengkap.

## Pendekatan yang dipertimbangkan
- **A. Lapisan stack (dipilih)**: menjelaskan "fullstack fokus backend".
- B. Meja kerja/monitor: mirip hero Next.js sekarang.
- C. Partikel: ramai, kurang bercerita.

## Diserahkan ke pembuat
Tipografi, jarak, detail animasi, susunan file.

## Perlu dicek pemilik
Link demo SIMANIS (`arkas.smkn2cmi.sch.id`); dua pengalaman tanpa tanggal selesai tampil "Present".
