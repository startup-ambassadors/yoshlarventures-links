# Yoshlar Ventures — havolalar sahifasi

QR kod va bio uchun bitta sahifali havolalar sayti. Hech qanday build yoki kutubxona kerak emas: oddiy HTML, CSS va ozgina JavaScript.

## Fayllar

- `index.html` — sahifaning o'zi
- `assets/logo.png` — logotip
- `assets/favicon.png` — brauzer ikonkasi
- `.nojekyll` — GitHub Pages fayllarni o'zgartirmasdan berishi uchun

## GitHub Pages'ga joylash

1. GitHub'da yangi repozitoriy oching (masalan, `yoshlarventures-links`).
2. Shu papkadagi barcha fayllarni repozitoriy ildiziga yuklang.
3. **Settings → Pages** bo'limida **Source: Deploy from a branch**, branch `main`, papka `/ (root)` ni tanlang.
4. Bir-ikki daqiqadan keyin sahifa `https://<username>.github.io/yoshlarventures-links/` manzilida ochiladi.

O'z domeningizni (masalan, `links.yoshlarventures.uz`) ulash uchun Pages sozlamasidagi **Custom domain** maydoniga domenni yozing va DNS'da `CNAME` yozuvini `<username>.github.io` ga yo'naltiring.

## Havolalarni o'zgartirish

Ijtimoiy tarmoqlar ro'yxati `index.html` oxiridagi `const L=[...]` massivida turadi. Har bir qator: ikonka, nom, qisqa yozuv, havola.
