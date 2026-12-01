# Math Warriors — acuan implementasi proposal

> Integrasi fungsional native terverifikasi: **52/52 EditMode, 64/64 PlayMode**, tanpa failure/skip, pada snapshot identik Assets proyek utama dalam salinan QA terisolasi. Alur pemain memakai MapSelection, MathShop, dan CharacterSelection asli; CampaignWorld hanya entry kompatibilitas. Bukti final: `QA/integration-acceptance-*` dan `QA/NATIVE_ACCEPTANCE_VERIFIED.json`. Kualitas painted untuk 20 monster tambahan **belum tuntas**; lihat batas kualitas di bawah.

Sumber: `PROPOSAL PEMOGRAMAN GAME_KELOMPOK 3_ 2025B_MATH WARRIORS .pdf` (13 halaman; versi dengan spasi sebelum `.pdf`). SHA-256 `bc8b8364bc1e82be9a66ffa54f9b1b48a3c1f5798fd2c38d2d4370a55c7c81f3`.

## Persyaratan sumber

- hlm 4: Math World, Crystal of Knowledge pecah; kumpulkan kembali melalui perjalanan dan musuh utama.
- hlm 5–6: Single Player; Math Warrior (serang), Math Archer (bidik target jawaban), Magic Math Battle (matematika menentukan skill), Math Runner (jalur jawaban dan rintangan), Ninja Math (kombinasi soal/rintangan/musuh), Final Challenge. Jenis tantangan tidak sama dengan tingkat kesulitan.
- hlm 7–8: EXP, Coin, Crystal, Item, Skill, Character/Skin, Upgrade, bantuan karakter dan ramuan. Lima wilayah berikut menggunakan empat operasi aritmetika dasar, bukan pecahan/desimal dari guidebook lama.
- hlm 8: Addition Kingdom: Sum Slime, Add Goblin, Calculator Imp (mini boss), Lord Sum (boss). Subtraction Desert: Minus Bat, Subtract Scorpion, Sand Calculator (mini boss), Dune Devourer (boss). Multiplication Forest: Multiply Bug, Multiplication Orc, Twin Brute (mini boss), Multiplica (boss). Division Ruins: Divide Bat, Division Golem, Divider Knight (mini boss), Divisora (boss). Chaos Valley: Chaos Slime, Trickster Goblin, Math Mimic, Chaos Knight (mini boss), The NULL (boss).
- hlm 8: boss memberi kristal, badge, coin, EXP dan membuka map berikutnya. Lord Sum memakai penjumlahan berurutan; Multiplica menguji combo; Divisora shield dengan jawaban benar; The NULL menggabungkan operasi dan mekanik.
- hlm 8–9: sesudah story, Daily Math Challenge; Endless Math/Survival; Boss Rematch (Hard/Nightmare); Achievement & Collection; Personal Best. Rekor Best Wave, Best Score, Accuracy, Best Combo, waktu tercepat.
- hlm 9: Main Menu → Map → Challenge → Reward → Upgrade → Challenge berikutnya.

## Keputusan implementasi yang tidak ditentukan angka pastinya oleh proposal

- Kampanye memakai 5 encounter per map (25 total). Empat map awal menempatkan varian elite di encounter ketiga; mini boss keempat, boss kelima. Chaos memakai tiga monster biasa, mini boss, boss.
- Lima jenis tantangan diperkenalkan berurutan di map pertama kemudian dipakai ulang dengan operasi sesuai wilayah. The NULL mengubah jenis tantangan tiap soal.
- Nama Arion/Lyria/Kael/Raven dan gambar karakter mempertahankan proyek awal. Syarat buka dan balancing akan dijelaskan melalui data game, bukan diklaim sebagai angka wajib proposal.
- Save kampanye memakai prefix baru, terpisah dari progres Forest lama. Scene, aset, dan tutorial Forest lama dipertahankan sebagai latihan.
- Daily memakai tanggal lokal perangkat, bukan layanan server; reward sekali per tanggal. Personal best tersimpan lokal, tanpa leaderboard online.
- Sihir mengikuti digit satuan hasil jawaban benar: 0–3 Bolt (+6 damage), 4–6 Guard (perisai 6), 7–9 Mend (+8 HP). Keputusan ini menghubungkan hasil matematika dengan efek nyata, bukan hanya nama tombol rune.
- Endless membawa HP dan skor antargelombang. Setelah kalah, RETRY memulai run baru pada wave 1, HP penuh, skor 0; rekor terbaik sebelumnya tetap tersimpan.
- Arion tersedia sejak awal; Lyria terbuka setelah boss Map 1, Kael setelah boss Map 2, Raven setelah boss Map 4. Syarat lama berbasis Forest/Dark Castle tidak dipakai sebagai acuan kampanye baru.
- Aset monster tambahan berupa artwork 2D prosedural orisinal; bukan gambar final dari ilustrator dan bukan sekadar mengganti nama aset lama.

## Verifikasi revisi native terbaru

- UI peta/shop/karakter memakai scene dan Canvas asli; endgame/koleksi/rekor adalah panel pada ForestUIView di MapSelection, bukan hub/Canvas kampanye kedua.
- Dua scene kampanye kini menyimpan satu kamera masing-masing. Setelah izin pengguna bahwa perubahan scene sudah tersimpan, patch hanya menambahkan record kamera/root reference; seluruh objek sebelumnya dan GUID dipertahankan. Sebelas scene nonkampanye beserta metadata (22 file) identik dengan backup sebelum integrasi.
- XML final: 52/52 EditMode dan 64/64 PlayMode Passed, nol failed/skipped. Perjalanan nyata melalui tombol Region/Encounter mencakup tepat 1–25 sampai The NULL, kemudian seluruh sistem endgame.
- 32 PNG GPU asli 1280×720 di `QA/visual-native-final/`; semua decode/nonblank, manifest cocok, laporan overflow glyph kosong. Pemeriksaan memakai glyph yang benar-benar dirender pada kedua sumbu, bukan preferred height pada font auto-size.
- Arion/Numeron memakai kanvas presentasi dengan kompensasi padding kaki; regresi GPU mengukur tinggi badan/kaki di viewport tetap. Damage pedang terjadi pada pose strike sebelum recovery, dengan input tetap terkunci selama animasi.
- Hasil kemenangan menggunakan tepat tiga slot Image yang beralih dari kosong ke penuh dengan pop/shine; perfect dan partial reward diperiksa. Kartu/Inspector binding asli tetap dipakai, font/margin/detail diperbaiki tanpa menimpa scene CharacterSelection.
- Regresi teardown mereproduksi reward tertunda setelah restorasi save; versi final menghentikan coroutine/update kampanye dan Forest sebelum restore, termasuk perlindungan Dispose berulang. Tes kamera juga mencakup kamera tidak ada/disabled/RenderTexture/display lain dan inisialisasi ulang.
- ProductName QA `MathWarriorsIntegrationQA`; 2.669 file snapshot Assets proyek utama tetap identik sejak run dimulai. Preferences asli pemain dibandingkan dengan snapshot dan tidak berubah.
- Validator file aset final: PASS, 7.706 checks, 765 PNG, 671 ekspor refinement, nol error. Ini validasi file/GUID/alpha/hash, bukan penilaian kualitas lukisan.
- **Belum tuntas secara artistik:** 20 monster tambahan masih geometris/prosedural; Lyria/Kael/Raven memakai artwork tubuh penuh dengan tween/efek; arena regional memakai ulang ilustrasi asli dengan tint. Belum ada roster 21 monster painted/animasi lukis baru atau lima arena biome painted baru setara menu.
- Kompilasi source runtime/editor/tes exit 0 dengan warning API obsolete; belum build/launch standalone dan belum check-in UVCS/publikasi.

## Baseline terverifikasi sebelum revisi integrasi UI

- Unity 6000.6.0f1: **52/52 EditMode** dan **40/40 PlayMode** lulus, tanpa failure atau skip pada run akhir.
- Tes perjalanan menekan tombol UI untuk setiap encounter 1–25 sampai The NULL, memeriksa lima kristal/ending, lalu membuka Daily, Survival, Rematch, Collection, dan Records. Animasi dipercepat khusus pada tes perjalanan; tes interaksi lain juga dijalankan pada kecepatan normal.
- **22 screenshot GPU asli 1280×720** dibuat dan diperiksa; pengukuran overflow teks bernilai nol. Screenshot memakai fixture progres QA, bukan save pemain.
- Save pengguna dibandingkan dengan snapshot sebelum pengujian: tidak ada perubahan pada key progres kampanye/Forest, SelectedCharacter, atau IntroductionCompleted.
- Delapan scene lama dan metadata scene dibandingkan dengan backup: tidak dihapus atau diubah. Dua scene kampanye ditambahkan, masing-masing dengan tepat satu referensi controller stabil.
- Aset baru: 21 spesies × 4 pose = 84 sprite monster, lima arena + satu peta dunia, empat ekspor karakter; total 94 PNG. Semua termuat sebagai Sprite pada PlayMode.
- Guidebook 20 halaman, teks dapat dicari, seluruh halaman dirender dan diperiksa. Hash sumber/core pada metadata PDF cocok dengan source yang diuji.
- Bukti mesin: `QA/campaign-final-summary.json`, XML/log per suite, `QA/ACCEPTANCE_VERIFIED.json`, `QA/source-change-audit.json`, dan `QA/visual-final/`.

Batas verifikasi: belum membuat atau menjalankan build standalone, belum check-in UVCS/publikasi remote. Aset monster/latar baru berupa ilustrasi prosedural; Lyria/Kael/Raven memakai artwork tubuh penuh dengan tween/efek, bukan animasi lukis frame-by-frame baru. Petunjuk menjalankan tersedia di `PLAY_AND_VERIFY.md`.

