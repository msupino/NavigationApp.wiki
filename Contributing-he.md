<div dir="rtl">


🇬🇧 [English](Contributing)

# תרומה לפרויקט

תודה על התעניינותכם בתרומה ל-NavAid! זהו פרויקט קוד פתוח שמבוסס על JavaScript פשוט (ללא build steps, ללא bundler, ללא transpiler).

## הגדרת סביבת עבודה

1. **פתחו** את התיקיה ב- VS Code או עורך אחר.
2. **ערכו** קבצים ב- `docs/` — HTML, CSS, JavaScript.
3. **בדקו** את השינויים: `node --check docs/app/core.js` (ודאו שאין שגיאות תחביר).
4. **פתחו** `docs/index.html` בדפדפן.

## תהליך העבודה

1. **צרו branch** מ- `main`:
   ```bash
   git checkout main
   git checkout -b תכונה-שלי
   ```
2. **בצעו שינויים** — ערכו, בדקו, וודאו.
3. **דחפו** ופתחו Pull Request ל- `main`:
   ```bash
   git push origin תכונה-שלי
   ```
4. בכל PR נפתחת תצוגה מקדימה אוטומטית ב- `https://msupino.github.io/NavigationApp/pr/NNN/`.

## תקני קוד

- **JavaScript**: ES6, ללא imports חיצוניים, משתנים גלובליים ב- `window`.
- **HTML**: `data-i18n` לתרגום, שמירה על מבנה סרגל הכלים.
- **CSS**: משתני CSS, לא רטינה.
- **אין build step**: שמירה על plain HTML/CSS/JS.
- **Cache-bust**: כל `?v=` ב- `index.html` חייבים להיות שווים (CI בודק).
- **אין קובצי Unity**: הקבצים חיים ב- `original-plotter` branch.

## תרגום

לתוספת תרגום חדש:
1. הוסיפו מפתח ל-`docs/app/core.js` (ברירת המחדל האנגלית) ואם רוצים תרגום — דריסה ב-`docs/i18n/he/strings.js`.
2. הוסיפו `data-i18n="מפתח"` לאלמנט ב- HTML.
3. פתחו PR.

## רעיון לשיפור / דיווח על באגים

יש רעיון לשיפור או רוצים לדווח על באג?  
פתחו Issue ב- [GitHub Issues](https://github.com/msupino/NavigationApp/issues) וכללו:
- דפדפן + OS
- צעדים לשחזור
- תוצאה צפויה מול תוצאה בפועל

</div>
