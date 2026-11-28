# دعوة زفاف كريم و روان

- `public/index.html` — صفحة الدعوة (التاريخ والقاعة جوّه `LAYERS` → `date` و `venue`)
- `public/song.mp3` — الموسيقى
- `server.js` + `package.json` — سيرفر Node بسيط (من غير مكتبات) لرفعه على Railway

## التشغيل محلياً
    npm start      # http://localhost:3000

## الرفع على Railway
1. ارفع الفولدر على GitHub (أو استخدم `railway up` من الـ CLI).
2. في Railway: New Project → Deploy from GitHub repo → اختار الريبو. هيتعرف تلقائياً على Node ويشغّل `npm start`.
3. Settings → Networking → Generate Domain.

لينك زر "View Location": عدّل `mapUrl` في `CONFIG` جوّه `public/index.html`.
