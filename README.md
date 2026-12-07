# Portfolio Semester 1 V18 - Direct Navigation

Desain V11 dipertahankan, dengan tipografi Poppins 700/400 pada menu utama dan penutup. Musik MP3 disimpan di folder yang sama dengan index.html.

## Audio
- Halaman mencoba memutar audio langsung saat dimuat. Autoplay bersuara tetap bergantung pada izin browser dan iframe Google Sites.
- Jika diblokir, klik/tap di dalam halaman atau ikon musik. Loop native aktif dan event ended memiliki fallback; musik tetap berjalan antar-submenu.
- Klik ikon musik untuk menjeda atau memutar kembali. Jeda manual dihormati.
- Volume awal 45% pada browser yang mendukung volume programatik.

## Hosting
Ekstrak ZIP. Jalankan `vercel login`, `vercel`, lalu `vercel --prod` dari folder ini setelah memeriksa preview. Tidak perlu framework/build. Atau gunakan static hosting lain.

Di Google Sites pilih Insert > Embed > By URL, masukkan URL hosting, publish, lalu uji autoplay/klik/loop. Bila Google Sites memblokir audio, buka URL hosting langsung di tab baru. Browser tetap bisa menolak autoplay bersuara meski hosting mandiri.

Aset visual dan embed eksternal memerlukan internet serta izin asli. Periksa hak penggunaan musik dan izin berbagi dokumen/foto sekolah sebelum publikasi.

V15: wallpaper khusus submenu menggunakan URL poster Doomsday, dengan wallpaper utama sebagai cadangan dan overlay 70 persen. Akses URL eksternal belum terverifikasi.

Main menu icon width: clamp(76px,12vw,150px).

V16: progress bar dan tombol Jentikkan Jari tersinkron di main menu dan submenu. Empat bab unik harus dikunjungi; Mulai lagi mengatur progres kembali ke 0%.

V17: Snap sound is played from snap-effect.mp3 only after the unlocked Snap button is pressed. Music is ducked during the effect where volume control is supported.

V18: Menu teks Home, Sosial Media, Scope, Highlights, dan Gallery di kanan atas. Navigasi langsung memakai alur incursion yang sama; Home di submenu tidak menghapus progres.
