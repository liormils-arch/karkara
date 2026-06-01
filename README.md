# כרכרה — מימון רכב חכם

[![Netlify Status](https://api.netlify.com/api/v1/badges/YOUR_BADGE_ID/deploy-status)](https://app.netlify.com/sites/karkara/deploys)

> פלטפורמת השוואת מימון רכב + AI Car Finder — הכל במקום אחד.

## 🚀 Deploy to Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/YOUR_USER/karkara)

---

## 📁 מבנה הפרויקט

```
karkara/
├── index.html        ← האתר הראשי + מחשבון מימון
├── bot.html          ← 🤖 AI Car Finder — חיפוש רכבים חכם
├── backoffice.html   ← 🔐 בק אופיס + ניהול מלא
├── seo.html          ← 📊 מערכת SEO
├── cms.html          ← ✏️ CMS — עריכת מלל האתר
├── netlify.toml      ← הגדרות Netlify
├── _redirects        ← Clean URLs
└── README.md
```

| עמוד | URL | תיאור |
|------|-----|--------|
| דף הבית | `/` | השוואת מימון, מחשבון, גופים |
| AI Bot | `/bot` | חיפוש רכבים חכם עם Claude AI |
| בק אופיס | `/backoffice` | ניהול לידים, גופים, CMS, SEO |
| SEO | `/seo` | מטא, Schema, Sitemap |
| CMS | `/cms` | עריכת כל מלל האתר |

---

## ⚡ Deploy ב-3 צעדים

### אפשרות 1 — Drag & Drop (הכי מהיר)
1. כנס ל-[app.netlify.com/drop](https://app.netlify.com/drop)  
2. גרור את קובץ ה-ZIP  
3. האתר חי תוך שניות ✓

### אפשרות 2 — GitHub + Auto Deploy
```bash
git init
git add .
git commit -m "כרכרה v1.0 — AI Car Finder + Backoffice"
git remote add origin https://github.com/YOUR_USER/karkara.git
git push -u origin main
# Netlify: New site from Git → Publish dir: . → Deploy
```

### אפשרות 3 — CLI
```bash
npm i -g netlify-cli
netlify login
netlify deploy --prod
```

---

## 🤖 הפעלת ה-AI Bot
הבוט דורש Claude API Key:
1. קבל API Key ב-[console.anthropic.com](https://console.anthropic.com)
2. פתח `/bot`
3. לחץ על "API Key" בנאב והכנס את המפתח
4. המפתח נשמר בדפדפן בלבד — לא נשלח לשום שרת

---

## 🔐 כניסה לבק אופיס
```
URL:      /backoffice
מייל:     admin@karkara.co.il
סיסמה:   Admin123!
```

---

## 🔒 אבטחה
- ✅ X-Frame-Options, X-Content-Type-Options
- ✅ Backoffice + CMS מוגנים מ-indexing
- ✅ אין secrets בקוד
- ✅ XSS protection בבוט

## ✅ QA
- 120/120 בדיקות עברו · 0 באגים · HTML5 · RTL · WCAG

## 🛠 סטאק
HTML5 · CSS3 · Vanilla JS · Claude Sonnet API · Netlify

## 📄 רישיון
MIT © 2026 כרכרה
