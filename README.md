# Ceria

Demo web media sosial bergaya kartun yang penuh warna: playful, tapi tetap rapi seperti aplikasi sosial modern. Seluruh aplikasi hidup dalam **satu file HTML** (`index.html`) tanpa dependensi eksternal: font, ikon Phosphor, avatar, dan ilustrasi postingan sudah ter-embed, jadi bisa dibuka offline langsung dari browser.

**Demo langsung:** https://koesopo236-eng.github.io/ceria-social/

## Fitur

- Feed postingan dengan suka (animasi ledakan hati), komentar, bagikan, dan simpan
- Cerita (stories) dengan viewer, progress bar, dan navigasi keyboard
- Composer: tulis postingan, lampirkan ilustrasi, emoji, batas 280 karakter, confetti saat tayang
- Polling interaktif dengan hasil live
- Pencarian feed real-time plus empty state
- Halaman Jelajah, Disimpan, dan Profil
- Panel notifikasi dan pesan
- Mode terang dan mode malam (tersimpan di localStorage)
- Responsif: navigasi bawah khusus mobile
- Dukungan `prefers-reduced-motion` dan label aksesibilitas

## Cara menjalankan

Unduh atau buka `index.html` di browser apa pun. Tidak perlu server, build, atau internet.

## Teknologi

- HTML + CSS + JavaScript vanilla (satu file, sekitar 1,8 MB karena aset ter-embed)
- Font: Baloo 2 dan Nunito (ter-embed sebagai woff2)
- Ikon: Phosphor Icons (sprite SVG inline)
- Ilustrasi dan avatar: dibuat dengan AI image generation, gaya kartun vektor outline tebal. Prompt lengkap ada di `ASSETS.md`

## Catatan

Semua akun, angka, dan konten di dalam aplikasi adalah data contoh untuk demo desain, bukan layanan sungguhan.
