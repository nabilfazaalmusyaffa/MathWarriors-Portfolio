# MATH WARRIORS — Forest Zone MVP

## Menjalankan di Unity
1. Buka folder proyek ini di Unity 6000.6.0f1.
2. Tunggu impor dan kompilasi selesai; pastikan Console tidak menunjukkan error merah.
3. Buka `Assets/Scenes/MainMenu/MainMenu.unity` lalu tekan Play.
4. Alur: Main Menu → Introduction → Character Selection (Arion) → Tutorial → Forest Level Select → level 1–10. Menu Map dan Shop memakai ilustrasi tombol yang sudah ada, tanpa tombol menu baru.

## Scene dan aset
- `ProjectSettings/EditorBuildSettings.asset` mendaftarkan 8 scene aktif; empat scene ForestMVP menyimpan Canvas, latar Forest, dan controller yang terhubung. Tutorial mempertahankan scene dan ilustrasi aslinya.
- Frame Arion dan Slime Numeron dari folder Drive berada di `Assets/Resources/ForestZone/`; asal tiap file dicatat dalam `Assets/ForestZoneAssetSources.json`.
- Monster level 2–10 di `Assets/Resources/ForestZone/Enemies/Level02`–`Level10`. Masing-masing memiliki `Idle.png`, `Attack.png`, `Hurt.png`, `Defeat.png`. Gambar monster tambahan merupakan ilustrasi MVP satu pose per keadaan, bukan animasi final. Ganti file PNG pada path yang sama bila ilustrasi tim sudah tersedia; pertahankan `.meta` agar referensi tidak terputus.
- Level 5 adalah mini-boss Bramble Sentinel; level 10 Addrax adalah boss akhir Forest Zone (Map 1), bukan boss akhir cerita. Map lain dan Math Shop adalah preview, belum bisa dimainkan/berbelanja.

## Kontrol dan progres
- Pilih satu dari empat jawaban. Benar → Arion otomatis maju, menyerang, dan kembali; salah → monster menyerang. Tidak ada WASD, joystick, atau tombol serangan manual.
- Progres dan koin tersimpan di PlayerPrefs. Level berikutnya terbuka setelah level sebelumnya menang.

## Pengujian
- Test Runner/EditMode dan PlayMode tersedia di `Assets/Tests/`. Test PlayMode memeriksa Canvas dan sprite Forest Battle, navigasi gambar Main Menu, jawaban benar/salah serta gerakan otomatis, dan preview Map/Shop.
- Build macOS Intel berada di `MathWarriorsMVP.app` (lokasi lokal dihapus) (dibuat dari salinan proyek untuk menghindari konflik dengan Editor yang sedang terbuka). Windows build belum dibuat.
- Pengujian klik dengan pointer fisik dan hasil komposisi visual terakhir tetap perlu dicek di Game view Unity pada komputer yang menampilkan jendela grafis; batchmode tidak menyediakan raycast UI yang dapat diandalkan untuk kontrol asli sekalipun.
