# ADITAMA HR — Production Releases

Repository publik khusus distribusi **rilis resmi** ADITAMA HR kepada pengguna operasional.

## Tujuan
- Menyediakan APK Android dan paket Windows resmi.
- Menjadi sumber unduhan untuk pengguna Production.
- Menyimpan catatan rilis, checksum SHA-256, dan aset rilis yang sudah disetujui.

## Aturan wajib
1. Hanya paket yang telah mendapat persetujuan eksplisit pemilik aplikasi yang boleh diterbitkan.
2. Build harus menggunakan konfigurasi Firebase Production: `aditama-hr`.
3. Jangan pernah mengunggah kandidat Testing atau build development.
4. Jangan mengubah Firestore Rules, indexes, Functions, Storage rules, data, atau konfigurasi Production melalui proses rilis rutin tanpa persetujuan eksplisit terpisah.
5. Jangan mengunggah signing key, service-account key, token, file .env, atau rahasia lainnya.
6. Setiap rilis resmi harus memakai tag versi yang jelas dan catatan perubahan.
7. Sertakan checksum SHA-256 untuk semua paket instalasi.
8. Jangan menghapus atau mengganti aset rilis lama tanpa persetujuan.

## Gerbang persetujuan rilis
- [ ] Kandidat telah diuji pada repository Testing.
- [ ] Unit test dan build platform lulus.
- [ ] Pengujian perangkat Android/Windows selesai.
- [ ] Firebase project dan application configuration diverifikasi sebagai Production.
- [ ] Versi dan catatan perubahan diperiksa.
- [ ] Persetujuan eksplisit pemilik aplikasi telah diberikan.
- [ ] SHA-256 dihitung dan diverifikasi.
- [ ] GitHub Release dipublikasikan setelah semua langkah di atas selesai.

## Repository terkait
- Kode sumber privat: [aditama-hr-source](https://github.com/Aditamagroup01/aditama-hr-source)
- Build pengujian: [aditama-hr-testing-releases](https://github.com/Aditamagroup01/aditama-hr-testing-releases)
- Repository rilis lama (arsip historis, jangan gunakan untuk rilis baru): [aditama-app-releases](https://github.com/Aditamagroup01/aditama-app-releases)

**Peringatan:** Repository ini adalah jalur distribusi Production. Tidak ada publikasi otomatis dari branch Development atau repository Testing.
