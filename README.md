# Case 2 — Dua nama untuk field pencarian

Developer A memilih `searching` untuk field pencarian. Developer B memilih `search-product` agar nama field spesifik untuk produk. Keduanya mengubah baris input yang sama dari versi dasar.

## Situasi yang diamati

### Timeline commit per branch

![Diagram riwayat commit main, developer-a, dan developer-b](docs/timeline-commit.svg)

Diagram menunjukkan percabangan kode dan merge pada `faef409` serta `4f3e9f1`. Commit dokumentasi `74d51eb` dan `e5b6d1a` dirinci dalam tabel.

| Branch | Commit | Kondisi |
| --- | --- | --- |
| `main` | `c41fcdc` | Form dasar memakai `search-input`. |
| `developer-a` | `598e522` | Developer A mengganti nama field menjadi `searching`. |
| `developer-a` | `34c6f07` | Input disesuaikan menjadi `type="text"` dan `name="searching"`. |
| `developer-a` | `5c113c6` | README menjelaskan arah merge untuk demo konflik. |
| `developer-b` | `3ae1fb0` | Developer B mengganti nama field menjadi `search-product`. |
| `developer-b` | `3a97eaa` | Input disesuaikan menjadi `type="text"` dan `name="search-product"`. |
| `main` | `faef409` | PR #1 dari `developer-a` digabung ke `main`. Isi form di `main` memakai `searching`. |
| `developer-b` | `4f3e9f1` | Merge `main` pada `faef409` ke `developer-b`. Hasil input memakai `search-product`. |
| `main` | `74d51eb` | Dokumentasi timeline dan langkah penyelesaian konflik. |
| `main` | `e5b6d1a` | Dokumentasi marker dan hasil resolusi. |

Kedua branch developer berasal dari `c41fcdc`. Setelah PR A digabung, perubahan `main` masuk ke `developer-b` melalui `4f3e9f1`. Pada riwayat yang diperiksa, `developer-b` belum digabung kembali ke `main`.

## Soal

Kamu adalah Developer B. Setelah perubahan Developer A masuk ke `main`, bagaimana kamu mengenali konflik pada field pencarian, memilih nama field yang tepat, dan menyelesaikan merge ke `developer-b` sebelum PR ke `main` dilanjutkan?

## Menampilkan masalah

Pada saat PR Developer A masuk ke `main`, perbandingan `developer-b` dengan `main` menunjukkan **Can’t automatically merge**. Kedua branch mengubah baris input yang sama: `main` memakai `searching`, sedangkan `developer-b` memakai `search-product`. Saat `main` digabung ke `developer-b`, Git meminta keputusan manual untuk baris tersebut.

Pada clone baru, branch `developer-b` sudah berisi commit resolusi `4f3e9f1`, sehingga menarik `main` saat ini tidak menampilkan konflik tersebut. Untuk mengulang kondisi **sebelum resolusi** tanpa mengubah branch `developer-b`, jalankan dari repository yang bersih:

```powershell
git switch -c replay-case-2 3a97eaa
git merge faef409
git status --short
```

Commit `3a97eaa` adalah kondisi Developer B sebelum merge, sedangkan `faef409` adalah kondisi `main` setelah PR Developer A masuk. Perintah `git merge` akan berhenti dengan `CONFLICT (content)` pada `index.html`; `git status --short` menampilkan `UU index.html`. Buka file itu untuk melihat marker konflik. Nama setelah marker penutup dapat berupa `faef409`, karena replay menggabungkan commit tersebut secara langsung.

Jika hanya ingin melihat konflik, batalkan replay dengan `git merge --abort`. Langkah penyelesaian di bawah mendokumentasikan kejadian asli pada branch `developer-b` sebelum commit `4f3e9f1` dibuat.

## Flowchart penyelesaian konflik

```mermaid
flowchart TD
    start([Mulai]) --> prA["Buat dan merge PR developer-a ke main"]
    prA --> compare["Bandingkan developer-b dengan main"]
    compare --> fetch["git fetch origin"]
    fetch --> switchB["git switch developer-b"]
    switchB --> pullB["git pull<br/>Perbarui branch lokal"]
    pullB --> pullMain["git pull origin main<br/>Gabungkan main ke developer-b"]
    pullMain --> conflict{"Konflik ditemukan?"}

    conflict -->|Ya| inspect["Buka index.html dan baca marker<br/>HEAD = developer-b, main = incoming"]
    inspect --> choose["Pilih search-product dari developer-b<br/>Menggunakan meaningful name"]
    choose --> edit["Edit manual<br/>Hapus input searching dan semua marker"]
    edit --> test["Uji form dengan kata kunci dan input kosong"]
    test --> stage["git add index.html<br/>git status"]
    stage --> commit["Continue merge / git commit"]
    commit --> push["git push origin developer-b"]

    conflict -->|Tidak| verify["Periksa git status dan hasil merge"]
    verify --> push
    push --> pr["Periksa PR developer-b ke main"]
    pr --> merge["Merge PR jika siap"]
    merge --> done([Selesai])
```

Perintah `git pull` pada `developer-b` menggunakan upstream yang sudah diatur. Untuk menarik `main` dengan cara merge, pastikan konfigurasi pull menggunakan merge. Jika Git meminta strategi integrasi, gunakan `git pull --no-rebase origin main`.

Alur mengikuti proses Case 2. Saat konflik muncul, baca marker dan edit `index.html` secara manual sebelum melanjutkan merge. Cabang tanpa konflik menunjukkan jalur ketika Git berhasil menggabungkan perubahan otomatis.

## Langkah Penanganan konflik

### 1. Pull request Developer A ke main

PR #1 memakai `main` sebagai base dan `developer-a` sebagai compare. GitHub menampilkan **No conflicts with base branch**, sehingga perubahan A dapat digabung secara otomatis. PR ini kemudian masuk ke `main` melalui commit `faef409`.

![PR Developer A tanpa konflik](docs/images/01-pr-developer-a.png)

### 2. Perbandingan Developer B dengan main

Setelah PR A masuk, perbandingan `developer-b` dengan `main` menampilkan **Can’t automatically merge**. Kedua branch memiliki nilai berbeda pada baris input di `index.html`. PR tetap dapat dibuat, tetapi konflik perlu diselesaikan sebelum merge.

![Perbandingan Developer B dengan main](docs/images/02-perbandingan-developer-b.png)

### 3. Beralih ke Developer B dan memperbarui branch

Gambar memperlihatkan pemilih branch di GitHub Desktop. Pilih `developer-b`, lalu ambil informasi remote dan perbarui branch lokal dari `origin/developer-b`.

```powershell
git fetch origin
git switch developer-b
git pull
```

![Pemilih branch di GitHub Desktop](docs/images/03-pilih-branch.png)

### 4. Tarik perubahan main ke developer-b

Di GitHub Desktop, pilih **Merge into developer-b**, lalu pilih `main`. Setelah fetch, perintah berikut menggabungkan `main` terbaru dari remote ke branch aktif.

```powershell
git pull origin main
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

Dalam contoh ini, baris input di antara `<<<<<<< HEAD` dan `=======` adalah versi `developer-b` yang aktif. Baris di antara `=======` dan `>>>>>>> main` adalah versi `main` yang masuk. Ketiga marker hanya penanda konflik yang perlu dihapus setelah memilih kode final.

Nama setelah marker bergantung pada referensi yang digabung. Git dapat menampilkan `origin/main` atau hash commit jika referensinya berbeda.

### 8. Memilih nama field dan menghapus marker

Pilih `search-product` karena nama itu menjelaskan tujuan field secara spesifik. Konsep meaningful name membantu pembaca kode memahami bahwa field digunakan untuk mencari produk. Nama `searching` lebih umum.

Saat `main` digabung ke `developer-b`, pilihan pada editor konflik berarti

- **Current / Mine** = `developer-b` → `search-product`.
- **Incoming / Theirs** = `main` → `searching`.

Untuk resolusi manual, buka `index.html`, pertahankan baris input `search-product`, lalu hapus baris `searching` beserta `<<<<<<< HEAD`, `=======`, dan `>>>>>>> main`. Jika membuka konflik di VS Code melalui GitHub Desktop, pilih **Accept Current Change** pada bagian input sebagai alternatif. Pilihan ini mempertahankan kode `developer-b` yang digunakan untuk pencarian produk. Periksa hasilnya sebelum menandai konflik selesai.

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

Setelah push, periksa kembali PR dari `developer-b` ke `main`. Jika GitHub menunjukkan tidak ada konflik, PR dapat digabung. Screenshot terakhir menunjukkan kesiapan melanjutkan merge. Commit `4f3e9f1` mencatat merge yang sudah selesai di `developer-b`; perintah di atas menjelaskan langkah saat resolusi dilakukan.

Untuk membatalkan merge yang masih berlangsung, gunakan `git merge --abort`.

## Hasil akhir

Pada commit `4f3e9f1`, branch `developer-b` memuat satu input `name="search-product"` setelah konflik dengan `main` diselesaikan. Nama ini menunjukkan tujuan pencarian produk secara spesifik. Pada riwayat yang diperiksa, `main` masih memakai `searching`. Hasil resolusi masuk ke `main` setelah PR `developer-b` digabung.

## Review

### Penyebab konflik

Developer A dan B berangkat dari commit dasar `c41fcdc` dan mengubah baris input yang sama di `index.html`. A memilih `searching`, sedangkan B memilih `search-product`. Ketika perubahan `main` ditarik ke `developer-b`, Git menemukan perubahan yang bertumpang tindih dan memerlukan keputusan manual tentang nama field.

Pada resolusi ini, kode **Current / Mine** dari `developer-b` dipertahankan karena `search-product` merupakan meaningful name yang menjelaskan objek pencarian.

### Cara mencegah konflik

#### Work discipline

- Sepakati nama field sebelum beberapa orang mengubah form yang sama. Gunakan nama yang menjelaskan tujuan field dan pastikan referensi di kode tetap sesuai.
- Bagi pekerjaan berdasarkan komponen jika memungkinkan dan tinjau perubahan kecil secara berkala agar perubahan yang bertumpang tindih terlihat lebih awal.

#### Git discipline

- Perbarui branch fitur dari remote dan `main` sebelum membuka PR. Contoh saat bekerja di `developer-b` dan sebelum perubahan `main` digabung:

  ```sh
  git fetch origin
  git switch developer-b
  git pull
  git pull origin main
  ```

- Jika muncul konflik, periksa marker, pilih kode final, lalu uji form dan periksa `git status` sebelum melanjutkan merge.
- Gunakan PR untuk menggabungkan perubahan ke `main`. Tinjau nama field dan uji form dengan kata kunci serta input kosong sebelum merge.
