# Yakuniy nazorat savollari

**Akademik ko‘nikmalar va kasbiy kompetentlik** fanidan yakuniy nazorat savollari va javoblari: 12 ta mavzu, 50 ta savol.

Sayt oddiy HTML, CSS va JavaScript'da yozilgan. Server, framework yoki o‘rnatish talab qilinmaydi.

## Imkoniyatlar

- Barcha 50 ta savol bitta ro‘yxatda, qidiruv bilan
- 12 ta mavzu bo‘yicha alohida ko‘rish
- Savolga bosilganda javob pop-up oynada ochiladi
- «Oldingi» / «Keyingi» tugmalari va klaviatura (← → va Esc)
- Telefon va kompyuter uchun moslashgan dizayn

## Papkalar tuzilishi

```
.
├── index.html            # asosiy sahifa
├── assets/
│   ├── css/style.css     # dizayn
│   ├── js/app.js         # sahifa mantig‘i
│   ├── js/data.js        # barcha savol va javoblar
│   └── img/background.jpg
├── .nojekyll
├── .gitignore
└── README.md
```

## Kompyuterda ochish

`index.html` faylini brauzerda oching. Boshqa hech narsa kerak emas.

## GitHub Pages orqali internetga chiqarish

1. GitHub'da yangi repozitoriy yarating (masalan, `yakuniy-savollar-akk`).
2. Shu papkadagi barcha fayllarni repozitoriyga yuklang (pastdagi buyruqlar yoki **Add file → Upload files**).
3. Repozitoriyda **Settings → Pages** bo‘limiga kiring.
4. **Source** qismida **Deploy from a branch** ni tanlang, branch sifatida `main`, papka sifatida `/ (root)` ni tanlab **Save** bosing.
5. Bir-ikki daqiqadan keyin sayt shu manzilda ochiladi: `https://<foydalanuvchi-nomi>.github.io/<repozitoriy-nomi>/`

### Terminal orqali yuklash

```bash
git init
git add .
git commit -m "Birinchi versiya"
git branch -M main
git remote add origin https://github.com/<foydalanuvchi-nomi>/<repozitoriy-nomi>.git
git push -u origin main
```

## Savollarni tahrirlash

Barcha savollar `assets/js/data.js` faylida. Har bir savol shunday ko‘rinishda:

```js
{
  "q": "Savol matni",
  "a": [
    "p:Oddiy abzats matni",
    "b:Punkt (ro'yxat bandi), **qalin matn** ham mumkin"
  ]
}
```

- `p:` bilan boshlangan qator oddiy abzats bo‘ladi
- `b:` bilan boshlangan qator punkt bo‘ladi
- `**matn**` qalin ko‘rinadi

Savollar soni o‘zgarsa, `index.html` ichidagi «12 ta mavzu · 50 ta savol» yozuvlarini ham yangilang.
