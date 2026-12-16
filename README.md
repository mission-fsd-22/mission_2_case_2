# Case 2 — Dua nama untuk field pencarian

Developer A memilih `searching` untuk field pencarian. Developer B memilih `search-product` agar nama field spesifik untuk produk. Keduanya mengubah baris input yang sama dari versi dasar.

## Branch demo

- `main` menyimpan form dasar dengan field `search-input`.
- `developer-a` mengganti ID dan name menjadi `searching`.
- `developer-b` mengganti ID dan name menjadi `search-product`.

Buka `index.html` di browser untuk mencoba form pada setiap branch.

## Memunculkan konflik

Mulai dari working tree yang bersih. Jalankan perintah berikut.

```powershell
git switch developer-b
git merge developer-a
git status
```

Git akan menandai baris input yang bertabrakan. Pada merge ini, bagian `HEAD` berasal dari `developer-b`, sedangkan bagian setelah `=======` berasal dari `developer-a`.

## Menyelesaikan konflik

1. Edit `index.html` dan pertahankan satu input dengan `id="search-product"` dan `name="search-product"`.
2. Hapus marker `<<<<<<<`, `=======`, dan `>>>>>>>`. Pastikan referensi field lain memakai nama yang sama jika ada.
3. Buka halaman di browser. Coba kata kunci produk dan input kosong.
4. Selesaikan merge setelah hasilnya sesuai.

```powershell
git diff --check
git add -- index.html
git commit -m "Resolve product search field conflict"
git status
```

Untuk membatalkan percobaan saat merge masih berlangsung, gunakan `git merge --abort`. Setelah merge diselesaikan, konflik tidak akan muncul lagi saat branch yang sama digabungkan tanpa perubahan baru.