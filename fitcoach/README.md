# FitCoach Pro — راهنمای نصب و دیپلوی

## ساختار پروژه
```
fitcoach/
├── index.html       ← اپ اصلی
├── manifest.json    ← PWA config
├── sw.js            ← Service Worker
├── vercel.json      ← Vercel config
├── api/
│   └── chat.js      ← Backend (AI API)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## مرحله ۱ — آپلود روی GitHub
1. برو به github.com و یه repo جدید بساز (اسمش مثلاً `fitcoach`)
2. این فایل‌ها رو آپلود کن (drag & drop)

## مرحله ۲ — دیپلوی روی Vercel
1. برو به vercel.com — با GitHub اکانتت لاگین کن
2. روی "Add New Project" کلیک کن
3. repo که ساختی رو انتخاب کن
4. قبل از deploy، روی "Environment Variables" کلیک کن و اضافه کن:
   - Name: `ANTHROPIC_API_KEY`
   - Value: کلید API ات از console.anthropic.com
5. روی Deploy کلیک کن ✅

## مرحله ۳ — نصب روی iPhone
1. لینک Vercel ات رو توی Safari باز کن
2. روی آیکون Share (مربع با فلش) کلیک کن
3. "Add to Home Screen" رو بزن
4. تمام! آیکون روی صفحه اصلی ظاهر میشه

## مرحله ۴ — نصب روی لپ‌تاپ
1. لینک رو توی Chrome باز کن
2. توی نوار آدرس یه آیکون نصب (⊕) ظاهر میشه
3. کلیک کن و Install بزن
