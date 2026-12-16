# Case 2 — Dua nama untuk field pencarian

Developer A memilih `searching` untuk field pencarian. Developer B memilih `search-product` agar nama field spesifik untuk produk. Keduanya mengubah baris input yang sama dari versi dasar.

## Timeline commit per branch

![Diagram riwayat commit main, developer-a, dan developer-b](docs/timeline-commit.svg)

Diagram menunjukkan riwayat sampai commit `faef409`. Commit dokumentasi timeline ini belum ditampilkan.

| Branch | Commit | Kondisi |
| --- | --- | --- |
| `main` | `c41fcdc` | Form dasar memakai `search-input`. |
| `developer-a` | `598e522` | Developer A mengganti nama field menjadi `searching`. |
| `developer-a` | `34c6f07` | Input disesuaikan menjadi `type="text"` dan `name="searching"`. |
| `developer-a` | `5c113c6` | README menjelaskan arah merge untuk demo konflik. |
| `developer-b` | `3ae1fb0` | Developer B mengganti nama field menjadi `search-product`. |
| `developer-b` | `3a97eaa` | Input disesuaikan menjadi `type="text"` dan `name="search-product"`. |
| `main` | `faef409` | PR #1 dari `developer-a` digabung ke `main`. Isi form di `main` memakai `searching`. |

Kedua branch developer berasal dari `c41fcdc`. Saat ini `developer-b` belum digabung ke `main`. Karena keduanya mengubah baris input yang sama, penggabungan A dan B memerlukan pemilihan nama field.

## Pencatatan penyelesaian konflik

### 1. Pull request Developer A ke main

PR #1 memakai `main` sebagai base dan `developer-a` sebagai compare. GitHub menampilkan **No conflicts with base branch**, sehingga perubahan A dapat digabung secara otomatis. PR ini kemudian masuk ke `main` melalui commit `faef409`.

![PR Developer A tanpa konflik](docs/images/01-pr-developer-a.png)

### 2. Perbandingan Developer B dengan main

Setelah PR A masuk, perbandingan `developer-b` dengan `main` menampilkan **Can’t automatically merge**. Kedua branch memiliki nilai berbeda pada baris input di `index.html`. PR tetap dapat dibuat, tetapi konflik perlu diselesaikan sebelum merge.

![Perbandingan Developer B dengan main](docs/images/02-perbandingan-developer-b.png)

### 3. Beralih ke Developer B dan memperbarui branch

Gambar memperlihatkan pemilih branch di GitHub Desktop. Pilih `developer-b`, lalu ambil informasi remote dan perbarui branch lokal dari `origin/developer-b`.

```powershell
git switch developer-b
git fetch origin
git pull --ff-only origin developer-b
```

![Pemilih branch di GitHub Desktop](docs/images/03-pilih-branch.png)

### 4. Tarik perubahan main ke developer-b

Di GitHub Desktop, pilih **Merge into developer-b**, lalu pilih `main`. Setelah fetch, perintah berikut menggabungkan `main` terbaru dari remote ke branch aktif.

```powershell
git pull --no-rebase origin main
```

GitHub Desktop memperingatkan bahwa satu file akan mengalami konflik.

![Merge main ke developer-b](docs/images/04-merge-main.png)

### 5. Git mendeteksi konflik

Dialog **Resolve conflicts before Merge** menunjukkan konflik pada `index.html`. Buka file tersebut untuk memilih hasil akhir. Gunakan `git status` untuk memeriksa file yang masih konflik.

![Dialog resolusi konflik](docs/images/05-resolve-conflicts.png)

### 6. Kondisi awal index.html

Pada contoh ini, `HEAD` menunjuk ke `developer-b`, sedangkan bagian setelah `=======` berasal dari `main`. Karena itu, input `search-product` berada di atas pemisah dan `searching` berada di bawahnya.

![Marker konflik dalam index.html](docs/images/06-marker-konflik.png)

### 7. Arti marker konflik

Pada merge `main` ke `developer-b`, Git menampilkan marker berikut di `index.html`.

```text
<<<<<<< HEAD
<input type="text" name="search-product" />
=======
<input type="text" name="searching" />
>>>>>>> main
```

- `<<<<<<< HEAD` menandai awal perubahan pada branch aktif, yaitu `developer-b` dalam contoh ini.
- `=======` memisahkan perubahan branch aktif dari perubahan yang masuk.
- `>>>>>>> main` menandai akhir perubahan dari `main` yang sedang digabungkan.

Nama setelah marker bergantung pada referensi yang digabung. Git dapat menampilkan `origin/main` atau hash commit jika referensinya berbeda.

### 8. Memilih nama field dan menghapus marker

Pilih `search-product` karena nama itu menjelaskan tujuan field secara spesifik. Konsep meaningful name membantu pembaca kode memahami bahwa field digunakan untuk mencari produk. Nama `searching` lebih umum.

Pada screenshot, atribut yang digunakan adalah `name="search-product"`. Atribut `name` menentukan nama data form. Jika elemen juga memerlukan pengenal DOM, atribut `id="search-product"` dapat ditambahkan dengan memastikan referensi terkait tetap sesuai.

Hapus ketiga marker dan baris input yang tidak dipilih. Hasil pada screenshot menyisakan satu input.

```html
<input type="text" name="search-product" />
```

![Kode setelah konflik diselesaikan](docs/images/07-kode-hasil-resolusi.png)

### 9. Menandai konflik selesai dan melanjutkan merge

Buka `index.html` di browser. Uji kata kunci produk dan input kosong. Setelah hasilnya sesuai, masukkan file ke staging dan periksa statusnya.

```powershell
git diff --check
git add -- index.html
git status
```

GitHub Desktop menampilkan **All conflicted files have been resolved** dan **0 conflicted files** setelah file ditandai selesai. Tombol **Continue merge** dapat digunakan untuk melanjutkan merge.

![GitHub Desktop siap melanjutkan merge](docs/images/08-continue-merge.png)

Buat merge commit dengan **Continue merge** di GitHub Desktop atau perintah berikut.

```powershell
git commit -m "Resolve product search field conflict"
git status
git push origin developer-b
```

Setelah push, periksa kembali PR dari `developer-b` ke `main`. Jika GitHub menunjukkan tidak ada konflik, PR dapat digabung. Screenshot terakhir menunjukkan kesiapan melanjutkan merge, sehingga commit dan push di atas merupakan langkah berikutnya.

Untuk membatalkan merge yang masih berlangsung, gunakan `git merge --abort`.
