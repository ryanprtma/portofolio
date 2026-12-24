# Panduan deploy web portofolio

Web portofolio adalah HTML statis di folder `site/`. GitHub Actions (`.github/workflows/deploy.yml`) mengirimnya ke Netlify tanpa proses build.

| Kejadian | Hasil | Kredit deploy Netlify |
| --- | --- | --- |
| Pull request ke `main` | Tautan preview muncul sebagai komentar di pull request | 0 |
| Merge atau push ke `main` | Situs production diperbarui | 15 |

Deploy hanya berjalan bila isi `site/`, `netlify.toml`, atau workflow berubah.

Alamat production saat ini: https://infallible-euclid-2dedf8.netlify.app

## Struktur

```
site/index.html                 halaman portofolio
site/images/                    gambar (buat folder ini bila diperlukan)
netlify.toml                    folder publish dan header
.github/workflows/deploy.yml    deploy otomatis
```

File lama di root repo (`index.html`, `css/`, `images/`, `scripts/`) tidak lagi ikut terkirim. Hapus setelah isinya tidak diperlukan.

## Menghubungkan Netlify

Repo ini sudah punya dua secret di bawah, dan deploy 7 Desember 2026 berhasil memakainya. Ikuti langkah ini hanya bila token kedaluwarsa atau Anda pindah ke akun atau situs Netlify lain.

1. **Ambil Project ID.** Buka situs Anda di Netlify, lalu **Project configuration > General > Project information** dan salin **Project ID**. Di tampilan baru, buka **Manage** dan salin **App ID**. Nilainya sama.
2. **Buat token.** Buka https://app.netlify.com/user/applications#personal-access-tokens, pilih **New access token**, beri nama misalnya `github-actions-portofolio`, pilih tanggal kedaluwarsa, lalu **Generate token**. Token hanya ditampilkan sekali.
3. **Simpan sebagai secret.** Buka https://github.com/ryanprtma/portofolio/settings/secrets/actions, pilih **New repository secret** (atau edit yang sudah ada), lalu isi:

   | Nama | Nilai |
   | --- | --- |
   | `NETLIFY_AUTH_TOKEN` | token dari langkah 2 |
   | `NETLIFY_SITE_ID` | Project ID dari langkah 1 |

4. **Matikan build bawaan Netlify.** Bila situs juga tersambung langsung ke repo ini di Netlify, hentikan build otomatisnya supaya satu push tidak men-deploy dua kali.
5. **Uji.** Buka https://github.com/ryanprtma/portofolio/actions/workflows/deploy.yml dan pilih **Run workflow** di branch `main`. Ini deploy production.

Jangan menaruh token di file, commit, atau chat.

## Batas gratis

Paket gratis berbasis kredit memberi 300 kredit per bulan, dibagi semua situs dalam akun. Jadi paling banyak 20 deploy production per bulan, dan kurang dari itu karena trafik juga memakai kredit (20 per GB, 2 per 10.000 request). Bila kredit habis, semua situs di akun dijeda sampai bulan berikutnya. Kumpulkan perubahan di pull request, periksa lewat preview, lalu merge sekaligus.

Angka diperiksa 24 Desember 2026 di https://docs.netlify.com/manage/billing/billing-for-credit-based-plans/how-credits-work/. Akun lama mungkin memakai paket yang berbeda; cek halaman billing akun Anda.

## Bila deploy gagal

| Gejala | Perbaikan |
| --- | --- |
| `Secret ... belum diisi` | Isi secret lewat langkah 3 |
| `Unauthorized` atau `401` | Token kedaluwarsa atau dicabut; ulangi langkah 2 dan 3 |
| `Not Found` atau `404` | `NETLIFY_SITE_ID` salah atau milik akun lain; ulangi langkah 1 dan 3 |
| Production rusak setelah merge | Di Netlify, buka **Deploys**, pilih deploy sebelumnya, lalu **Publish deploy** (tanpa kredit) |
