# splitchit-website

Website Splitchit: landing page, kebijakan privasi, dan `app-ads.txt`. HTML statis tanpa build, dipasang di GitHub Pages dari branch `main` (root).

- Landing: `/` (`index.html`)
- Kebijakan privasi: `/privacy.html` (URL ini yang ditempel di Play Console, App Store Connect, dan AdMob)
- `app-ads.txt`: publisher AdMob Muffin Labs. Agar terbaca AdMob, file ini harus ada di root domain, jadi butuh domain sendiri (lihat di bawah).

## Masih kosong
- Situs sementara khusus Android. Saat app terbit di App Store: buka komentar 2 tombol App Store di `index.html` dan isi `[LINK APP STORE]`; kembalikan "Android dan iOS" / "iOS 16+" di deskripsi meta, JSON-LD `operatingSystem`, baris "Gratis · Android 8.0+", dan catatan merek dagang di footer (kedua halaman).
- Domain sendiri (seperti `rentzy.web.id`): tambahkan file `CNAME`, lalu ganti `https://fajarfebriyan.github.io/splitchit-website` di kedua HTML (canonical, og, JSON-LD).

Teks kebijakan privasi masih draf: cocokkan dengan Data Safety (Play Console) dan label privasi App Store sebelum rilis.
