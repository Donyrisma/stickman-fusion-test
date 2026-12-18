# stickman-fusion-test

Eksperimen: **satu video animasi stickman yang digabung dari beberapa animation framework sekaligus**, tiap mesin kebagian segmen sesuai kekuatannya. Semua dirender headless di CPU (tanpa GPU) dari sandbox.

**Video:** `stickman-fusion.mp4` — 1080x1920, 30 fps, 27,67 dtk, 1,43 MB, -14,1 LUFS / TP -3,7 dBFS.
**Tema:** "Kenapa gambar diam bisa terasa hidup?" (frame rate).

| Detik | Engine | Peran |
|---|---|---|
| 0,0 – 4,6 | **Remotion 4.0.550 + GSAP 3.15.1** | hook: stickman jalan & nge-dash, judul "KOK BISA JALAN?!" |
| 4,6 – 12,4 | **Manim 0.22.1** | diagram 1 fps vs 8 fps vs 24 fps |
| 12,4 – 15,2 | **Motion Canvas 3.17.2** | kartu follow di tengah (Renderers + chrome-headless-shell + exporter PNG buatan sendiri) |
| 15,2 – 23,2 | **Remotion + anime.js 3.2.2** | tangga fps 3→8→24, stickman makin mulus |
| 23,2 – 27,7 | **Manim 0.22.1** | CTA komentar "Tim 24 fps atau 60 fps?" |
| audio | **FFmpeg 5.1.9** + edge-tts + numpy | VO `id-ID-GadisNeural`, musik bed ducking, loudnorm 2-pass |

## Isi repo
- `stickman-fusion.mp4` — video final
- `poster.jpg` — frame hook (1080x1920)
- `contact-sheet.jpg` — 18 thumbnail untuk cek cepat kualitas
- `naskah.md` — timeline VO + teks layar + aturan brand
- `catatan-produksi.md` — kontribusi tiap engine per detik, yang gagal & alasannya, angka terukur, hasil QA

## Catatan penting
Motion Canvas **tidak punya CLI export**; repo ini menyimpan cara memaksa render headless lewat bundle esbuild + exporter PNG HTTP (detail di `catatan-produksi.md` bagian 2). Paket `motion-canvas` / `@motion-canvas/creator` juga 404 di npm.
