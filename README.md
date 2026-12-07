# Portofolio Digital Marketing – Faldi Ramadhan Firmansyah

Landing page portofolio digital marketing (pengalaman di SF Computer Rescue). Situs statis satu halaman: HTML, CSS, dan gambar tertanam, tanpa build step.

## Struktur

```
index.html   # seluruh halaman
vercel.json  # pengaturan Vercel (opsional)
```

## Menjalankan lokal

Buka `index.html` langsung di browser, atau jalankan server sederhana:

```bash
python3 -m http.server 3000
```

## Deploy ke Vercel

1. Masuk ke vercel.com dengan akun GitHub.
2. Klik **Add New → Project**, lalu pilih repositori ini.
3. Framework Preset: **Other**. Biarkan Build Command dan Output Directory kosong.
4. Klik **Deploy**.

Setiap `git push` ke branch `main` akan otomatis memperbarui situs.

## Yang perlu diganti

- Alamat email di tombol "Kirim email" (`email@contoh.com`) pada `index.html`.
