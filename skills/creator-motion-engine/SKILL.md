---
name: creator-motion-engine
description: Short-form creator production: 3D character video, animation formats, history film, motion tricks, UI/UX contest entries and visual QC for Shorts/TikTok.
---

# Creator Motion Engine

One merged public skill bundle: 6 aligned modules in a single file. The core contract below wins on conflict; modules follow in routing order.

## Core contract (read first, wins on conflict)
1. Sample first: short preview (~30s or one clip) with stated time/cost, owner approval before the full render or paid work.
2. Everything important moves: real limb/body motion, not camera zoom alone; characters formed, not stiff.
3. Original characters, assets, scripts and music. Never copy another creator's assets/catalogue or claim their style as your own.
4. Narration in the owner's language, natural voice, sound mixed audibly into the video itself.
5. Visual QC before upload: spelling, safe margins, contrast, no clipped text, correct title suffix, frame-sheet check.
6. Paid render/voice cost is stated up front; API keys are never requested or written in chat.

## Module index
1. `video_3d_luwes`
2. `film_sejarah`
3. `sulap_motion`
4. `toi_animation`
5. `ui_ux_entry`
6. `impeccable_visual_qc_sahrulkan`

---

## Module: `video_3d_luwes`

### Video 3D Luwes (bersih, 25 Des 2026)

Sumber inspirasi yang dicek di GitHub (teks saja, tanpa menjalankan script repo):
bungrahman/muse-video-skills (terbaik: khusus Muse, vertikal, Three.js code-driven,
standar gerakan tokoh + lapisan hidup), matinsizen/ai-3d-animator-skill (prinsip
easing/anticipation/squash), Clara-Vale-Studio/3d-stickman-animation (ditolak:
stickman + Blender 5.0 tidak tersedia), systoai-design/astra-animation (clone kosong).
Skill ini tulisan sendiri, bukan salinan repo.

#### Aturan the owner (menang atas semua)
- Karakter bentukan 3D seperti gaya @bisagituya3d, tidak sama persis, bukan 2D kaku.
- Contoh sekitar 30 detik dulu, kirim ke the owner, tunggu setuju baru versi penuh/upload.
- Narasi upload the agent = laki-laki Indonesia asli; the second agent = perempuan permanen.
- Tempo tidak kecepatan; kalimat pendek santai; subtitle per frasa, kata kunci kuning.
- Target kualitas 90-100; QC frame awal-tengah-akhir sebelum kirim.

#### Anti-kaku (wajib, gagal satu = perbaiki)
1. Gerak mulai di kata pemicu narasi, bukan sesudahnya. Satu beat = satu aksi nyata.
2. Jalan = rig langkah nyata (kaki bergantian, lengan ayun berlawanan, badan naik-turun
   kecil), dilarang meluncur/goyang di tempat.
3. Tidak ada gerak linear: semua pakai easing; masuk dengan anticipation, mendarat
   dengan squash kecil, selesai dengan settle/overshoot halus.
4. Tokoh hidup di antara aksi: napas 3-4 detik, kedip tiap 2,5-5 detik (acak
   ter-seed), idle kecil bertujuan (geser berat, melirik, garuk, betulkan topi).
   Fase napas/kedip tiap tokoh tidak serempak.
5. Reaksi badan wajib: kaget mundur, tertawa membungkuk, menunjuk, jongkok, berputar.
   Ekspresi + mulut bicara mengikuti narasi; prop menempel di tangan.
6. Background diam (kecuali gerak alam sangat halus); gerak karakter yang utama,
   ambient bukan pengganti aksi.
7. Kamera punya alasan: push-in pelan ke subjek utama, subjek jadi hero frame,
   tempo shot memendek menuju klimaks. Bukan kamera keamanan diam total.
8. Cek antar-frame: bandingkan frame berurutan, pastikan posisi/pose benar-benar
   berubah sesuai aksi, bukan cuma bergeser.

#### Produksi di mesin ini (tanpa API berbayar)
- Jalur utama: Three.js/WebGL headless render frame -> ffmpeg (720x1280, 24-30 fps,
  H.264+AAC). Blender tidak tersedia, jangan janjikan render Blender.
- Satu gaya 3D konsisten per video; material berwarna dari palet, bukan abu default;
  bayangan kontak menyentuh tanah; cahaya berubah mengikuti emosi adegan.
- Tabel scene dulu: beat, narasi, aksi tokoh, kamera, suara. Kunci karakter & suara.
- Suara berlapis: bed alam, suara kehidupan jauh, foley kontak nyata (langkah, kain,
  kayu). Musik mengikuti emosi, tidak menutupi narasi.
- Preview frame awal-tengah-akhir dan dengarkan narasi sebelum render penuh.

#### Batasan jujur
- Ini 3D code-driven (Three.js), bukan generate video AI dan bukan Pixar; kualitas
  tergantung rig/pose yang dibuat. Kalau hasil masih kaku, katakan terus terang dan
  perbaiki rig-nya, jangan upload.
- ElevenLabs kredit terbatas: cek kredit sebelum narasi penuh; alternatif suara
  Indonesia natural per segmen agar subtitle sinkron.

---

## Module: `film_sejarah`

### Film Sejarah (the curated channel, 23 Des 2026 — teks bersih)
1. Sebut perkiraan waktu/biaya dulu; tes satu klip, baca biaya nyata, tunggu persetujuan the owner sebelum sisanya. Klip terkirim tidak dikirim ulang.
2. Cek fakta tiap tahun/nama/klaim ke sumber; tanpa sumber jangan dipakai.
3. Detik pertama ada kejadian fisik; dua bentuk: cerita bertulis atau trailer bioskop.
4. Wajah tokoh sejarah dari belakang/siluet/bayangan; wajah rekaan yang terpakai dinyatakan jujur.
5. Semua visual/musik dibuat baru; tidak mengunduh foto/cuplikan/lagu orang lain.
6. Periksa file jadi (frame, teks, sinkron, loudness) sebelum serah; laporkan kekurangan dengan jujur.
Skrip paket asal tidak dipasang. Kunci API diisi pemilik sendiri, tidak pernah diminta/dicetak/dipindah.

---

## Module: `sulap_motion`

### Sulap Motion (the curated channel, 23 Des 2026 — teks bersih)
- Pilih satu gaya visual yang cocok dengan cerita (kartun panggung, 3D explainer, pixel, papercraft, wayang siluet, chalkboard, dll) dan konsisten sampai akhir.
- Anti-PPT: adegan bergerak, karakter bereaksi, kamera/komposisi berubah mengikuti narasi; teks besar kinetik hanya untuk angka/kata kunci.
- Struktur: opener kuat -> masalah -> penjelasan visual bertahap -> klimaks -> penutup; suara narasi natural, musik/SFX mengikuti emosi.
- Render/preview dicek visual; iterasi perbaiki masalah terbesar dulu.
- Skrip, HTML contoh, dan library paket asal tidak dipasang/dijalankan. Biaya suara/render berbayar disebut dulu, menunggu persetujuan the owner; API key tidak pernah diminta/ditulis di chat.

---

## Module: `toi_animation`

### TOI Animation (the curated channel, 23 Des 2026 — teks bersih, tanpa engine/aset)
- Format 16:9 what-if second-person; karakter/aset/naskah/musik harus original, jangan menyalin aset/katalog pihak lain atau mengklaim gaya mereka sebagai milik the owner.
- Karakter: tapered limb tanpa jari/sarung, rambut massa penuh konsisten, wajah hidup (lip-sync, ekspresi, blink), prop menempel di tangan.
- Outline coretan tebal-tipis hanya karakter/hewan utama; background/prop bersih, rounded edges, tekstur detail.
- Directing aksi-reaksi rapat, semua elemen penting bergerak; adaptasi Shorts hanya bila the owner minta.
- Engine/render memakai tool Muse yang tersedia; paket asal tidak dipasang skripnya. Biaya render berbayar disebut dulu dan menunggu persetujuan the owner.

---

## Module: `ui_ux_entry`

### UI/UX Entry (bersih ringkas, 25 Des 2026)

Prinsip diadaptasi dari nextlevelbuilder/ui-ux-pro-max-skill (MIT, dicek teks saja).
Tanpa CLI, tanpa script, tanpa katalog besar, tanpa premium. Tulisan sendiri.
Skill ini TIDAK auto-aktif: baca hanya saat entry the contest platform berbentuk UI/game/web.
Bug bounty pakai bounty_eligibility_cost_gate + bug_bounty_hunt; video pakai video_3d_luwes.

#### Sebelum coding (30 detik, kunci 4 hal)
1. Jenis entry: game / shopfront / dashboard / landing / tool. Satu layar = satu tugas utama.
2. Style satu kata: playful, premium, retro, minimal, neon, cozy. Semua elemen ikut style itu.
3. Palet 60-30-10: 60% latar netral, 30% warna utama, 10% aksen untuk CTA/skor.
   Maksimal 3 warna + hitam/putih. Aksen hanya untuk hal terpenting.
4. Font maksimal 2: display untuk judul/skor, sans bersih untuk isi. Tanpa font
   eksternal berat; system stack atau satu Google Font bila aturan entry mengizinkan.

#### Layout
- Hierarki jelas dalam 3 detik: judul/score terbesar, aksi utama kedua, detail kecil terakhir.
- Satu CTA utama per layar, besar, kontras, jempol-friendly (min 44px).
- Spacing konsisten (kelipatan 4/8px), margin lega, jangan padat. Grupkan yang berhubungan.
- Game: HUD (skor/nyawa/waktu) tetap terbaca, area main tidak tertutup panel.
- Dashboard/shop: kartu sejajar, angka rata, label pendek, harga/skor menonjol.
- Kosong/loading/error state dibuat, bukan layar blank.

#### Kontras & keterbacaan (wajib)
- Teks isi kontras >= 4.5:1, teks besar >= 3:1. Jangan teks abu muda di latar putih.
- Ukuran isi min 14-16px; judul 2-3x isi. Line-height 1.4-1.6.
- Warna bukan satu-satunya penanda: tambah ikon/label (menang/kalah, stok habis).
- Teks tidak terpotong: uji kata terpanjang, tombol tidak overflow, wrap rapi.

#### Responsive (uji 3 lebar)
- 375px (HP the owner), 768px, 1440px. Screenshot ketiganya sebelum submit.
- HP: satu kolom, CTA tetap terlihat, tidak scroll horizontal, tap target >= 44px.
- Desktop: manfaatkan lebar (grid/panel samping), jangan kolom sempit di tengah kosong.
- Gambar/canvas skala proporsional; game canvas resize tanpa distorsi.

#### Anti-pattern (gagal satu = perbaiki)
- Gradien ungu-biru generik + kartu putih melayang tanpa alasan style.
- Semua elemen sama besar/sama warna (tidak ada hierarki).
- Emoji sebagai ikon UI utama; pakai SVG/CSS sederhana atau bentuk berwarna.
- Animasi berlebihan: gerak hanya untuk feedback (klik, skor naik, menang), 150-300ms, easing.
- Placeholder lorem/angka palsu tertinggal; semua teks sesuai tema entry.
- Border/shadow di semua elemen; pilih satu bahasa visual, konsisten radius.
- Modal/pop-up menutupi tugas utama tanpa jalan keluar jelas.

#### Checklist sebelum submit (target 90-100)
- [ ] Screenshot 375/768/1440: hierarki terbaca 3 detik, tidak ada teks terpotong/overflow.
- [ ] Palet 60-30-10, aksen hanya CTA/skor; font <= 2.
- [ ] Kontras lolos; CTA utama paling menonjol dan bisa ditap di HP.
- [ ] State kosong/loading/error/menang-kalah ada dan sesuai tema.
- [ ] Animasi feedback halus, tidak mengganggu; tidak ada emoji ikon utama.
- [ ] Uji fungsi lokal tetap jalan (skill ini tidak mengganti cek format/fee/deadline the contest platform).
- Skor internal < 90 = revisi visual dulu, jangan submit.

---

## Module: `impeccable_visual_qc_sahrulkan`

### Impeccable Visual QC untuk the second agent (versi bersih, teks saja)

Sumber: pbakaus/impeccable (Apache 2.0), release engine-v0.1.57,
diperiksa 27 Des 2026. Hanya prinsip critique/polish/typeset/layout
yang diambil dan ditulis ulang untuk video. Engine/binary/script
aslinya tidak dijalankan dan tidak dipasang.

#### Critique — nilai sebelum upload
- Lihat frame sheet pada ukuran HP. Dalam 1 detik pertama, jelas ini
  video apa? Kalau tidak, perbaiki hook visualnya.
- Skor jujur per aspek: kejelasan subjek, gerak karakter, keterbacaan
  teks, kontras warna. Aspek lemah disebut apa adanya, bukan ditutupi.
- Karakter harus benar-benar bergerak/berubah pose tiap adegan.
  Background diam itu wajar; karakter diam itu gagal.

#### Polish — sentuhan akhir
- Satu fokus visual per adegan; buang elemen yang tidak membantu cerita.
- Konsisten: gaya karakter, palet warna, dan posisi teks sama dari
  awal sampai akhir episode.
- Cek tepi frame: tidak ada teks/subjek terpotong, tidak ada area
  kosong besar yang terasa janggal.

#### Typeset — teks layar
- Teks besar, kontras tinggi terhadap background, terbaca di HP
  tanpa zoom. Maksimal dua baris, kata kunci saja.
- Jangan tutupi wajah/aksi karakter dengan teks.
- Ejaan Bahasa Indonesia benar; judul tetap suffix `| the channel`.

#### Layout — komposisi 9:16
- Subjek utama di tengah-atas, aman dari area UI Shorts (bawah untuk
  judul/tombol, kanan untuk ikon).
- Ruang napas seimbang; jangan semua elemen menumpuk di satu sisi.
- Thumbnail/frame pertama: subjek besar, ekspresi/aksi jelas,
  teks pendek bila ada.

#### Aturan yang tetap menang
- Narasi the approved narration voice tanpa fallback, kecuali the owner memerintahkan
  pengecualian langsung untuk episode itu.
- Paket QC ke the agent dan lolos dulu sebelum upload; pin komentar
  pertanyaan setelah upload.
- Laporan rutin disimpan diam; kesalahan dilaporkan.
