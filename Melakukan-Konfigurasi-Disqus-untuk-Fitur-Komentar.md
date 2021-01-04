Tema cosmo v2 menggunakan platform [disqus](https://disqus.com) untuk fitur komentar pada artikel. Disqus dipilih karena menyediakan notifikasi komentar baru ke pemilik melalui email sehingga tidak ada komentar baru yang terlewat. Selain itu, ada fitur emoji sebagai respon atau tanggapan terhadap isi artikel.

Untuk mengaktifkan disqus berikut langkah-langkah yang bisa dilakukan:
1. Jika belum memiliki akun disqus, Anda bisa membuat akun terlebih dahulu. Untuk mendaftar, kunjungi halaman berikut: [https://disqus.com/profile/signup](https://disqus.com/profile/signup)
2. Setelah memiliki akun disqus, selanjutnya daftarkan website yang kita punya di halaman ini [https://disqus.com/admin/create/](https://disqus.com/admin/create/)
3. Isikan kotak `Website Name` dengan nama unik dari website kita, semisal `desa-sukaraya` (**Penting: Isian ini akan kita gunakan pada langkah ke-6**). Untuk isian lain disesuaikan.
4. Tekan tombol `Create Site`
5. Selanjutnya buka berkas `partials/article.php` yang ada pada folder tema cosmo.
6. Pada `baris 69`, ganti `opensid-cosmo` dengan nama unik dari website kita (**Langkah 3**)
7. Simpan berkas tersebut.

Setelah melakukan hal di atas, kini notifikasi komentar akan dikirim ke email yang Anda gunakan untuk mendaftar disqus.

> Catatan: tiap kali Anda melakukan update tema cosmo, Anda perlu melakukan langkah 5 - 7
