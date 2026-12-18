# Catatan Produksi — stickman-fusion.mp4

**Tema:** "Kenapa gambar diam bisa terasa hidup?" (frame rate / animasi)
**Output:** 1080x1920 (9:16), 30 fps, **27,667 dtk**, 830 frame, **1.496.671 bytes (1,43 MB)**, H.264 High + AAC-LC 128k 48 kHz stereo. Tanpa watermark channel.

## 1. Framework yang benar-benar ikut berkontribusi

| Detik | Segmen | Engine | Kontribusi spesifik | Waktu render (wall) |
|---|---|---|---|---|
| 0,0 – 4,6 | HOOK | **Remotion 4.0.550 + GSAP 3.15.1** | Stickman digambar sebagai SVG React, gerak (jalan, nge-dash, ghost trail, judul "KOK BISA JALAN?!") diset lewat `gsap.timeline({paused:true})` lalu di-`seek()` per frame supaya deterministic (bukan realtime). | **16 dtk** / 138 frame |
| 4,6 – 12,4 | ISI 1 | **Manim 0.22.1** | Diagram matematis: judul "1 DETIK = BERAPA GAMBAR?", 3 baris strip stickman berlabel `1 fps` / `8 fps` / `24 fps` + panah kurung "…detik", angka counter. 236 frame sumber, di-trim ke 234 frame (7,8 dtk) saat assembly. | **8 dtk** / 236 frame (`--disable_caching`, CPU tanpa GPU) |
| 12,4 – 15,2 | FOLLOW (TENGAH) | **Motion Canvas 3.17.2** | Kartu "SEMUA TENTANG DUNIA" + "@syaiful.amin.id", tombol FOLLOW → FOLLOWING dengan centang, ripple ring, easing `easeOutBack`/`easeOutElastic` khas Motion Canvas. 84 frame = 2,800 dtk pas. | **±15 dtk** / 84 frame |
| 15,2 – 23,2 | ISI 2 | **Remotion 4.0.550 + anime.js 3.2.2** | Tangga fps 3 → 8 → 24: stickman di-interpolasi lewat `anime({targets, autoplay:false})` lalu `.seek(ms)` per frame, counter "FRAME 002/006/018" naik seiring fase, label "PATAH-PATAH / MULAI KEBACA / LANGSUNG NYATA". | **21 dtk** / 240 frame |
| 23,2 – 27,7 | CTA | **Manim 0.22.1** | "TIM 24 FPS" vs "TIM 60 FPS", panah konvergen, "KOMEN DI BAWAH!". 134 frame sumber, di-trim ke 132 (4,4 dtk). | **4 dtk** / 134 frame |
| seluruh | AUDIO | **FFmpeg 5.1.9** | concat 5 segmen (fps/scale/SAR disamakan), mux VO + musik, `loudnorm` 2-pass. Assembly: ±55 dtk. | — |

**Font brand** (Archivo Black + Plus Jakarta Sans 800) dipasang ke `/usr/share/fonts/truetype/brand/` supaya terlihat oleh Chromium, Manim (`manimpango.list_fonts()`) dan Remotion sekaligus — 3 engine, satu identitas visual.

## 2. Yang gagal / dicoba lalu ditinggalkan

- **Motion Canvas — tidak punya CLI export headless.** Paket npm `motion-canvas` dan `@motion-canvas/creator` **404** di registry; yang ada cuma `@motion-canvas/{2d,core,ui,vite-plugin}`. Export resmi nempel ke vite dev-server + HMR (`import.meta.hot.send('motion-canvas:export')`), jadi tidak bisa dipakai tanpa editor.
  **Jalur yang akhirnya jalan (buatan sendiri, bukan fitur resmi):** scene ditulis **imperatif tanpa JSX** → `esbuild --bundle --format=esm` (413 KB) → `bootstrap()` + `Renderer` dari `@motion-canvas/core` dijalankan di `chrome-headless-shell` milik Remotion → exporter PNG kustom (`static id='local/png'`) yang **POST base64 tiap frame** ke server Node di port 8799 → 84 PNG dirangkai FFmpeg. Butuh 4 kali iterasi bug:
  1. `new Rect()` tanpa argumen → `Cannot destructure property 'children' of 'undefined'` (harus `new Rect({...})`);
  2. `card.opacity.to(...)` → `.to is not a function` (signal MC 3.17 itu callable: `card.opacity(1, 0.26)`);
  3. `spring(...)` dipakai sebagai easing → `timingFunction is not a function` (`spring` adalah ThreadGenerator, easing yang benar `easeOutBack`/`easeOutElastic`);
  4. `onReplaced` harus `ValueDispatcher`, `size` harus `Vector2`, dan `logger` wajib punya `error/warn/info/...` — tanpa ini `render stop` diam-diam mengembalikan 0 frame.
- **Pencil2D, OpenToonz, Synfig, StykAnimate, blixvip/stick, SAM, Stickman-Studio:** aplikasi GUI desktop, tidak bisa headless di sandbox → tidak dipakai sama sekali.
- **6 repo bucket C:** tidak dipasang (butuh izin, sebagian API berbayar). Tidak ada panggilan ke apimart.ai, tidak ada akun baru, tidak ada referral link.
- **frameweaver:** repo 404.
- **Musik dari aset skill `reel-semutdunia`:** tidak dipakai; bed G–D–Em–C 104 BPM dibuat sendiri lewat numpy supaya bebas lisensi dan bisa di-duck presisi.
- **`followcard.mp4` (fallback Remotion untuk kartu follow):** sudah dirender (11 dtk) tapi akhirnya **tidak terpakai** karena Motion Canvas lolos.

## 3. Audio — angka TERUKUR

- VO: edge-tts `id-ID-GadisNeural`, `--rate=+12%`, 7 baris, di-trim silence (`silenceremove`, threshold -40 dB).
- Loudness akhir file MP4 (EBU R128 `ebur128=peak=true` pada file jadi):
  - **Integrated: -14,1 LUFS** (target -14)
  - **True peak: -3,7 dBFS** (batas -1,0, aman)
  - LRA: 1,6 LU
- Hasil ukur sebelum linear-normalize: I -20,41 LUFS / TP -3,97 → `loudnorm` pass 2 (`linear=true`) → mix.wav I -14,11 / TP -4,00.
- Musik: amplitudo 0,17, duck ke 30% tiap VO masuk, fade-in 1,5 dtk, fade-out 0,9 dtk, whoosh sintetis di 0,3 dtk.

## 4. QA frame (metode jujur: tanpa vision)

Aku **tidak bisa melihat video ini** (pipeline vision tidak tersedia di run ini), jadi QA-nya numerik: `ffprobe` + OCR `tesseract` per frame + statistik piksel. Silakan cek `contact-sheet.jpg` (18 thumbnail, jarak 42 frame) dan `poster.jpg` untuk konfirmasi visual.

- Teks terbaca OCR di frame final: t3,0 "KOK BISA JALAN?!" (typo "KO BISA" sudah dibetulkan lalu segmen di-render ulang), t5,0–9,5 "1 DETIK = BERAPA GAMBAR?" + label "detik", t13,0/t14,0 "SEMUA TENTANG DUNIA @syaiful.amin.id", t16,0–22,5 "PATAH-PATAH / 3 FPS / 1 DETIK = 3 GAMBAR / FRAME 002-018 / MULAI KEBACA / 24 FPS", t24,0–27,0 "TIM 24/60 FPS" + "KOMEN DI BAWAH!".
- Jumlah frame per segmen di file jadi = **138 / 234 / 84 / 240 / 132** — persis rencana (total 828, +2 frame padding AAC).
- Indikasi flicker: selisih absolut antar frame berurutan (skala 0-255, disamakan ke 180x320 grayscale) — HOOK mean 0,78 · MANIM s2 0,17 · MC 1,06 · LADDER 0,46 · MANIM s5 0,66. Puncak 22-37 hanya muncul di **batas antar segmen** (cut yang disengaja), bukan di dalam segmen → tidak ada flicker.
- Fade in/out kartu follow benar: frame 0 dan 62 = 1 warna solid (BG), frame 20/40 = 1257 warna + teks terbaca.
- Ukuran file 1,43 MB — jauh di bawah batas 10 MB (aman dari HTTP 413).

## 5. Kendala lingkungan

Sandbox: 3 vCPU (efektif 1 core untuk headless browser), 5 GB RAM, **tanpa GPU** (`libx264` software, swiftshader), `git clone` diblokir, `/tmp` tidak persisten → semua kerja di `/workspace`. Render Remotion sengaja dibatasi 4,6 + 8,0 dtk (bukan 14 dtk) supaya tetap masuk anggaran waktu; itu alasan segmen tengah dan diagram diserahkan ke Manim yang 3-8x lebih cepat.
