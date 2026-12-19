# Cara deploy (hapus file ini setelah selesai)

1. Ekstrak zip. Upload SEMUA isinya ke root repo `zidanealhalita/zidanealhalita` (branch `main`),
   termasuk folder `assets/` dan `.github/` (folder berawalan titik, pastikan ikut terupload).
   Cara termudah: pakai GitHub Desktop atau `git add . && git commit && git push`.
2. Settings > Actions > General > Workflow permissions > pilih "Read and write permissions".
3. Tab Actions > jalankan manual (Run workflow) dua workflow:
   - "Generate Snake" (membuat branch `output` berisi snake.svg)
   - "GitHub-Profile-3D-Contrib" (membuat folder profile-3d-contrib/)
4. Refresh profil. Snake dan 3D baru muncul setelah langkah 3 selesai (hijau).

Catatan:
- Kalau branch default bukan `main`, ganti `/main/` di URL README.
- Banner, divider, dan 3 diagram adalah SVG di folder assets/, jadi tidak bergantung layanan luar.
- Hanya kartu stats, top-langs, streak, typing, dan badge yang masih dari layanan luar.
