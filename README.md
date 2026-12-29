# edit-video-claude

Komposisi [Hyperframes](https://www.npmjs.com/package/hyperframes) 1080x1920, 30 fps, 95.2 saat, dalam dua bahagian: `index.html` (hook hingga modifikasi berus gigi) dan `bahagian-2.html` (lima posisi dan penutup).

Rakaman tidak disimpan di sini. Letak fail ini sebelum render:

- `assets/penuh-klip.mp4`: klip yang telah dipotong
- `assets/penuh-subjek.webm`: subjek tanpa latar (alpha), supaya teks boleh duduk di belakangnya
- `assets/penuh-suara.wav`: suara yang telah dibuang bunyi bising
- `assets/gambar/kad1.jpg` hingga `kad4.jpg` dan `bulu.jpg`: gambar berus gigi
- `assets/b2-klip.mp4`, `b2-subjek.webm`, `b2-suara.wav`: fail yang sama untuk bahagian 2, bermula dengan 22 bingkai terakhir bahagian 1
- `assets/gambar/pos1.jpg` hingga `pos5.jpg`: gambar lima posisi

```
npx hyperframes render . -q delivery -o output/b1.mp4
npx hyperframes render . -c bahagian-2.html -q delivery -o output/b2.mp4
```

Cantum: 50.0 saat pertama `b1.mp4`, kemudian `b2.mp4` dengan bingkai terakhir ditahan 0.8 saat.

Fon: Bricolage Grotesque (OFL). Ikon: Lucide (ISC). Kesan bunyi dijana sendiri.
