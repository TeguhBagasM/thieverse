# Portfolio Teguh Implementation Plan

> Dikerjakan langsung di sesi ini (superpowers:executing-plans). Tanpa commit sampai pemilik meminta.

**Goal:** Portfolio statis satu halaman dengan hero Three.js di `portfolio-teguh/`.

**Architecture:** HTML semantik + CSS token + ES modules. Konten di `js/data.js`, dirender `js/main.js`; 3D terpisah di `js/scene.js` dan hanya dimuat bila bisa dipakai.

**Tech Stack:** HTML, CSS, JavaScript, Three.js 0.170 (CDN, import map).

**Spec:** `docs/superpowers/specs/2026-12-25-portfolio-teguh-design.md`

## Global Constraints
Lebar mulai 320 px; warna solid tanpa gradasi; aksen lime; teks Inggris; tanpa build; aplikasi Next.js tidak diubah.

## Review Focus
- CDN Three.js gagal atau WebGL tidak ada: fallback SVG tetap tampil, konten lain jalan.
- `prefers-reduced-motion`: tidak ada animasi, semua konten terlihat.
- Filter project: hitungan benar dan variasi nama stack (MySQL/Mysql, Tailwind/Tailwind CSS) dianggap sama.
- Modal project tanpa demo/repo: tombolnya tidak muncul; Esc menutup dan fokus kembali.
- Layar 320 px: tidak ada scroll horizontal, menu bisa dibuka dan ditutup.

### Task 1: Aset dan data
- [ ] Salin gambar project, foto, CV ke `portfolio-teguh/assets/`
- [ ] `js/data.js`: export `profile, skills, experience, projects, services`; dibuat dari sumber repo
- [ ] Cek: `node` mengimpor data; 19 project, semua `cover` ada di disk

### Task 2: Halaman, gaya, interaksi
- [ ] `index.html`, `css/style.css`, `js/main.js` (render, tema, menu, filter, `<dialog>`, reveal)

### Task 3: Scene 3D
- [ ] `js/scene.js`: `initScene(container: HTMLElement): () => void`; tiga lapisan, drag putar, klik pilih, renggang saat scroll, jeda di luar layar

### Task 4: Verifikasi browser
- [ ] Butir Review Focus, lebar 320/768/1280, console tanpa error
