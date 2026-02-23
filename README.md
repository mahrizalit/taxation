# Taxation — Landing Page & Belajar CI/CD

Proyek sederhana: satu halaman HTML landing dan pipeline CI/CD dengan **GitHub Actions**.

---

## Isi proyek

| File / folder | Fungsi |
|---------------|--------|
| `index.html` | Halaman landing (HTML + CSS) |
| `.github/workflows/ci-cd.yml` | Definisi pipeline CI/CD (GitHub Actions) |

---

## Belajar CI/CD dari dasar

### Apa itu CI/CD?

- **CI (Continuous Integration)**  
  Setiap kali kode di-push, otomatis dijalankan: cek file, tes, validasi. Tujuannya: memastikan kode tetap “aman” dan konsisten.

- **CD (Continuous Deployment/Delivery)**  
  Setelah CI sukses, versi terbaru otomatis di-deploy (misalnya ke GitHub Pages) sehingga hasilnya bisa langsung dilihat.

### Alur di repo ini

1. Kamu **push** ke branch `main` (atau `master`).
2. GitHub Actions menjalankan workflow di `.github/workflows/ci-cd.yml`.
3. **Job `check`**: memastikan `index.html` ada dan punya struktur dasar (DOCTYPE, title).
4. **Job `deploy`**: hanya pada **push** ke `main`/`master`, hasilnya di-deploy ke **GitHub Pages**.

Jadi: **setiap push ke main = CI (cek) + CD (deploy)**.

---

## Cara menjalankan

### 1. Jalankan lokal

Buka `index.html` di browser (double-click atau lewat Live Server di VS Code).

### 2. Push ke GitHub & aktifkan CI/CD

1. Buat repo baru di GitHub (misalnya `taxation`).
2. Inisialisasi git dan push (ganti `USER` dan `REPO` dengan milikmu):

   ```bash
   git init
   git add .
   git commit -m "Landing page + CI/CD workflow"
   git branch -M main
   git remote add origin https://github.com/USER/REPO.git
   git push -u origin main
   ```

3. Buka repo di GitHub → tab **Actions**. Workflow **CI/CD Landing Page** akan berjalan.
4. Untuk **Deploy (GitHub Pages)**:
   - Repo → **Settings** → **Pages**
   - Source: **GitHub Actions**
   - Setelah workflow deploy selesai, situs ada di:  
     `https://USER.github.io/REPO/`

### 3. Coba ubah kode

- Edit `index.html` (misalnya ubah judul atau teks).
- Commit & push ke `main`.
- Lihat di **Actions**: job `check` lalu `deploy` jalan lagi → halaman di GitHub Pages ter-update.

---

## Memahami file workflow (`.github/workflows/ci-cd.yml`)

- **`on`**  
  Menentukan kapan workflow jalan (push/PR ke `main`/`master`).

- **`jobs`**  
  Satu workflow bisa punya banyak job. Di sini: `check` dan `deploy`.

- **`runs-on: ubuntu-latest`**  
  Job dijalankan di VM Ubuntu yang disediakan GitHub.

- **`steps`**  
  Urutan langkah dalam satu job (checkout, cek file, validasi, upload artifact, deploy).

- **`needs: check`**  
  Job `deploy` hanya jalan kalau job `check` sukses.

- **`if: github.event_name == 'push' ...`**  
  Deploy hanya pada **push** ke `main`/`master`, tidak pada Pull Request.

Dengan ini kamu bisa belajar CI/CD dari dasar: trigger → cek → deploy.

---

## Langkah lanjutan (opsional)

- Tambah job untuk **lint** HTML (misalnya dengan `html5validator` atau tool lain).
- Ganti `path: '.'` di upload artifact dengan folder build kalau nanti pakai generator static site (misalnya Eleventy, Vite).
- Tambah environment atau secret untuk deploy ke hosting lain (Vercel, Netlify, dll.).

Selamat belajar CI/CD.
