# Naskah — "Kenapa gambar diam bisa terasa hidup?"
Format: reel 9:16 (1080x1920), 30 fps, 27,7 detik. VO cewek Indonesia (edge-tts `id-ID-GadisNeural`, rate +12%).
Aturan brand: hook lewat VO di detik 1-3 · animasi "follow" di TENGAH · CTA komentar di akhir.

| Waktu | Segmen | Engine | Teks di layar | Voice over |
|---|---|---|---|---|
| 0,0–4,6 | HOOK | Remotion 4.0.550 + GSAP 3.15.1 | "DIEM LOH" / "(beneran diem)" → "KOK BISA / JALAN?!" | v1 0,9 dtk: "Eh, ini gambar diam loh. Kok bisa jalan?" |
| 4,6–12,4 | ISI 1 | Manim 0.22.1 | "1 DETIK = BERAPA GAMBAR?" · strip 1 fps / 8 fps / 24 fps + label "detik" | v2 5,0: "Kuncinya, satu detik dipecah jadi beberapa gambar."<br>v3b 8,8: "Satu fps patah-patah, delapan fps mulai kebaca." |
| 12,4–15,2 | FOLLOW (tengah) | Motion Canvas 3.17.2 | "SEMUA TENTANG DUNIA" · "@syaiful.amin.id" · tombol "FOLLOW" → "FOLLOWING" + centang | v5 12,7: "Sambil nonton, follow dulu ya." |
| 15,2–23,2 | ISI 2 | Remotion 4.0.550 + anime.js 3.2.2 | counter "FRAME 002/006/018" · "1 DETIK = 3 GAMBAR" · "3 FPS / 8 FPS / 24 FPS" · "PATAH-PATAH / MULAI KEBACA / LANGSUNG NYATA" · "otak yang nyambungin" | v7 15,6: "Gambarnya ganti cepet, otak yang nyambungin sendiri."<br>v4b 19,9: "Kalau 24 fps? Langsung kerasa nyata." |
| 23,2–27,7 | CTA | Manim 0.22.1 | "TIM 24 FPS" vs "TIM 60 FPS" · panah · "KOMEN DI BAWAH!" | v8b 23,3: "Tim 24 fps atau tim 60 fps? Komen!" |

## Baris VO final (terpakai)
1. `v1` 3,66 dtk — "Eh, ini gambar diam loh. Kok bisa jalan?"
2. `v2` 3,46 dtk — "Kuncinya, satu detik dipecah jadi beberapa gambar."
3. `v3b` 3,56 dtk — "Satu fps patah-patah, delapan fps mulai kebaca."
4. `v5` 2,23 dtk — "Sambil nonton, follow dulu ya."
5. `v7` 3,02 dtk — "Gambarnya ganti cepet, otak yang nyambungin sendiri."
6. `v4b` 3,12 dtk — "Kalau 24 fps? Langsung kerasa nyata."
7. `v8b` 3,63 dtk — "Tim 24 fps atau tim 60 fps? Komen!"

Dibuang: `v3` (6,99 dtk, kepanjangan — diganti `v3b`), `v4` & `v8` versi lama (teks direvisi), `v6` (tumpang tindih dengan `v7`).

## Audio
Musik bed dibuat sendiri di numpy (bukan aset siap pakai): progresi G–D–Em–C, 104 BPM, amplitude 0,17,
fade-in 1,5 dtk, fade-out 0,9 dtk, plus whoosh sintetis di 0,3 dtk. Ducking statis ke 30% tiap kali VO masuk.
