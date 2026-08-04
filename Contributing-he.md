<div dir="rtl">

🇬🇧 [English](Contributing)

# תרומה לפרויקט

NavAid הוא יישום HTML/CSS/JavaScript ללא build step. התרומות צריכות להיות
ממוקדות, דו־לשוניות ומכוסות בבדיקות.

## כללים

- אין להוסיף תלויות runtime ללא אישור מפורש. הרשימה העדכנית נמצאת ב־`docs/index.html`.
- ברירות המחדל באנגלית נמצאות ב־`docs/app/core.js`; הדריסות בעברית נמצאות
  ב־`docs/i18n/he/strings.js`. הקובץ האנגלי ב־`docs/i18n/en/strings.js` ריק בכוונה.
- שמירת מצב מותרת רק במפתחות `navaid.*`; יש לעדכן את רישום הסנכרון/המכשיר
  ב־`tests/settings-sync-allowlist.spec.js` ואת התיעוד.
- כל ערכי `?v=` ב־`docs/index.html` חייבים להיות זהים. תהליך הפריסה מחליף אותם ב־SHA.

## תהליך עבודה מחייב

כל שינוי מתחיל ב־Issue, ממשיך בענף תכונה שנוצר מ־`dev` מעודכן, ונכנס דרך Pull
Request אל `dev`. אין לבצע commit או push ישירות ל־`main` או ל־`dev`.

```bash
git fetch origin --prune
git switch dev
git pull --ff-only origin dev
git switch -c feature/<topic>
# עריכה ובדיקות
git push -u origin feature/<topic>
gh pr create --base dev --head feature/<topic> \
  --title "<title>" --body "Fixes #<issue>"
```

קוד של PR נבנה ונבדק כ־artifact מקומי ב־Actions בלבד; הוא אינו מפורסם תחת
ה־origin של אתר הייצור. לאחר המיזוג ל־`dev` השינוי מופיע ב־staging. קידום
`dev` ל־`main` הוא תהליך שחרור נפרד של המתחזקים.

הריצו `node --check` לכל JavaScript ששונה והוסיפו בדיקת `tests/*.spec.js`
לכל שינוי התנהגות.

[פתיחת Issue](https://github.com/msupino/NavigationApp/issues)

</div>
