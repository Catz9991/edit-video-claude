# edit-video-claude

Komposisi [Hyperframes](https://www.npmjs.com/package/hyperframes) 1080x1920, 30 fps, 4.9 saat.

Rakaman tidak disimpan di sini. Letak fail ini sebelum render:

- `assets/klip.mp4`: klip yang telah dipotong
- `assets/subjek.webm`: subjek tanpa latar (alpha), supaya teks boleh duduk di belakangnya
- `assets/suara.wav`: suara yang telah dibuang bunyi bising

```
npx hyperframes render . -q delivery -o output/video-siap.mp4
```

Fon: Bricolage Grotesque (OFL). Ikon: Lucide (ISC). Kesan bunyi dijana sendiri.
