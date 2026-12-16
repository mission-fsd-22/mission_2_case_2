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

### 7. Memilih hasil akhir dan menyelesaikan merge

Pertahankan nama `search-product` karena lebih spesifik untuk pencarian produk. Hapus marker konflik dan sisakan satu input berikut.

```html
<input type="text" name="search-product" />
```

Buka `index.html` di browser. Uji kata kunci produk dan input kosong. Setelah hasilnya sesuai, tandai konflik sebagai selesai dan buat merge commit.

```powershell
git diff --check
git add -- index.html
git commit -m "Resolve product search field conflict"
git status
git push origin developer-b
```

Setelah push, periksa kembali PR dari `developer-b` ke `main`. Jika GitHub menunjukkan tidak ada konflik, PR dapat digabung. Langkah ini merupakan tindak lanjut setelah kondisi pada screenshot keenam.

Jika ingin membatalkan merge yang masih berlangsung, gunakan `git merge --abort`.
