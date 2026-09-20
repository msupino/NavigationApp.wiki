<div dir="rtl">

🇬🇧 [English](Contributing)

# תרומה לפרויקט

NavAid הוא יישום HTML/CSS/JavaScript ללא build step. התרומות צריכות להיות
ממוקדות, דו־לשוניות ומכוסות בבדיקות.

## כללים

- אין להוסיף תלויות runtime ללא אישור מפורש. הרשימה העדכנית נמצאת ב־<span dir="ltr"><code>docs/index.html</code></span>.
- ברירות המחדל באנגלית נמצאות ב־<span dir="ltr"><code>docs/app/core.js</code></span>; הדריסות בעברית נמצאות
  ב־<span dir="ltr"><code>docs/i18n/he/strings.js</code></span>. הקובץ האנגלי ב־<span dir="ltr"><code>docs/i18n/en/strings.js</code></span> ריק בכוונה.
- שמירת מצב מותרת רק במפתחות <span dir="ltr"><code>navaid.*</code></span>; יש לעדכן את רישום הסנכרון/המכשיר
  ב־<span dir="ltr"><code>tests/settings-sync-allowlist.spec.js</code></span> ואת התיעוד.
- כל ערכי <span dir="ltr"><code>?v=</code></span> ב־<span dir="ltr"><code>docs/index.html</code></span> חייבים להיות זהים. תהליך הפריסה מחליף אותם ב־SHA.

## תהליך עבודה מחייב

כל שינוי מתחיל ב־Issue, ממשיך בענף תכונה שנוצר מ־<span dir="ltr"><code>dev</code></span> מעודכן, ונכנס דרך Pull
Request אל <span dir="ltr"><code>dev</code></span>. אין לבצע commit או push ישירות ל־<span dir="ltr"><code>main</code></span> או ל־<span dir="ltr"><code>dev</code></span>.

<div dir="ltr">

```bash
git fetch origin --prune
git switch dev
git pull --ff-only origin dev
git merge-base --is-ancestor origin/main dev || exit 1
git switch -c feature/<topic>
# עריכה ובדיקות
git push -u origin feature/<topic>
gh pr create --base dev --head feature/<topic> \
  --title "<title>" --body "Fixes #<issue>"
```

</div>

אם בדיקת ההיסטוריה נכשלת, יש להשתמש ב־PR תחזוקה שנבדק ולא לדחוף תיקון ישירות
לענף מוגן. פתחו PR כטיוטה כברירת מחדל. הריצו בדיקות ממוקדות מקומית ואת הסוויטה
המלאה ב־CI. לפני דחיפה נוספת ודאו שה־PR עדיין פתוח.

כיום PR מאותו מאגר מקבל גם תצוגה מקדימה מפורסמת תחת מקור הייצור.
מרחב השמות הנפרד לאחסון אינו גבול אבטחה; ראו [פריסה](Deployment-he).
לאחר המיזוג ל־<span dir="ltr"><code>dev</code></span> השינוי מופיע ב־staging. קידום ל־<span dir="ltr"><code>main</code></span> נעשה ב־PR נפרד.

הריצו <span dir="ltr"><code>node --check</code></span> לכל JavaScript ששונה והוסיפו בדיקת <span dir="ltr"><code>tests/*.spec.js</code></span>
לכל שינוי התנהגות.

[פתיחת Issue](https://github.com/msupino/NavigationApp/issues)

</div>
