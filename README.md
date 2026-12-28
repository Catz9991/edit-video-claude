# edit-video-claude

Komposisi [Hyperframes](https://www.npmjs.com/package/hyperframes) 1080x1920, 30 fps, 15.7 saat.

Rakaman tidak disimpan di sini. Letak fail ini sebelum render:

- `assets/penuh-klip.mp4`: klip yang telah dipotong
- `assets/penuh-subjek.webm`: subjek tanpa latar (alpha), supaya teks boleh duduk di belakangnya
- `assets/penuh-suara.wav`: suara yang telah dibuang bunyi bising

```
npx hyperframes render . -q delivery -o output/video-penuh.mp4
```

Fon: Bricolage Grotesque (OFL). Ikon: Lucide (ISC). Kesan bunyi dijana sendiri.
