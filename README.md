# Agenda Kantor

Planner agenda bulanan (tampilan Agenda dan Kalender). Data ada di `plan.json`.

## Pasang
1. Buat repo baru di GitHub, lalu upload `index.html`, `plan.json`, dan `README.md`.
2. Settings > Pages > Source: Deploy from a branch > `main` / root. Tunggu 1-2 menit, buka `https://USERNAME.github.io/NAMA-REPO/`.
3. Buat token: Settings akun > Developer settings > Personal access tokens > Fine-grained tokens. Pilih repo ini saja, izin Repository permissions > Contents: Read and write.
4. Buka halamannya, isi token di bagian Sinkron GitHub, lalu klik Simpan ke GitHub setelah mengubah agenda.

## Catatan
- Setiap halaman dibuka, data dimuat dari `plan.json`. Klik Simpan ke GitHub setelah edit, kalau tidak perubahan hilang saat reload.
- Repo publik berarti agenda bisa dibaca siapa saja. GitHub Pages untuk repo privat butuh paket berbayar.
- Token disimpan di browser perangkat itu saja. Pakai token khusus repo ini dan jangan dibagikan.
