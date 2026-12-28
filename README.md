# splitchit-website

Website Splitchit: landing page, kebijakan privasi, dan `app-ads.txt`. HTML statis tanpa build, dipasang di GitHub Pages dari branch `main` (root).

- Landing: `/` (`index.html`)
- Kebijakan privasi: `/privacy.html` (URL ini yang ditempel di Play Console, App Store Connect, dan AdMob)
- `app-ads.txt`: publisher AdMob Muffin Labs. Agar terbaca AdMob, file ini harus ada di root domain, jadi butuh domain sendiri (lihat di bawah).

## Masih kosong
- Tombol App Store di `index.html` (2 tombol) disembunyikan dalam komentar HTML. Saat app terbit di App Store: hapus komentarnya dan isi `[LINK APP STORE]`.
- Domain sendiri (seperti `rentzy.web.id`): tambahkan file `CNAME`, lalu ganti `https://fajarfebriyan.github.io/splitchit-website` di kedua HTML (canonical, og, JSON-LD).

Teks kebijakan privasi masih draf: cocokkan dengan Data Safety (Play Console) dan label privasi App Store sebelum rilis.
