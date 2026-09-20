<div dir="rtl">

🇬🇧 [English](Contributing)

# תרומה לפרויקט

NavAid הוא יישום HTML/CSS/JavaScript ללא build step. התרומות צריכות להיות
ממוקדות, דו־לשוניות ומכוסות בבדיקות.

## כללים

- אין להוסיף תלויות runtime ללא אישור מפורש. הרשימה העדכנית נמצאת ב־<bdi dir="ltr"><code>docs/index.html</code></bdi>.
- ברירות המחדל באנגלית נמצאות ב־<bdi dir="ltr"><code>docs/app/core.js</code></bdi>; הדריסות בעברית נמצאות
  ב־<bdi dir="ltr"><code>docs/i18n/he/strings.js</code></bdi>. הקובץ האנגלי ב־<bdi dir="ltr"><code>docs/i18n/en/strings.js</code></bdi> ריק בכוונה.
- שמירת מצב מותרת רק במפתחות <bdi dir="ltr"><code>navaid.*</code></bdi>; יש לעדכן את רישום הסנכרון/המכשיר
  ב־<bdi dir="ltr"><code>tests/settings-sync-allowlist.spec.js</code></bdi> ואת התיעוד.
- כל ערכי <bdi dir="ltr"><code>?v=</code></bdi> ב־<bdi dir="ltr"><code>docs/index.html</code></bdi> חייבים להיות זהים. תהליך הפריסה מחליף אותם ב־SHA.

## תהליך עבודה מחייב

כל שינוי מתחיל ב־Issue, ממשיך בענף תכונה שנוצר מ־<bdi dir="ltr"><code>dev</code></bdi> מעודכן, ונכנס דרך Pull
Request אל <bdi dir="ltr"><code>dev</code></bdi>. אין לבצע commit או push ישירות ל־<bdi dir="ltr"><code>main</code></bdi> או ל־<bdi dir="ltr"><code>dev</code></bdi>.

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
לאחר המיזוג ל־<bdi dir="ltr"><code>dev</code></bdi> השינוי מופיע ב־staging. קידום ל־<bdi dir="ltr"><code>main</code></bdi> נעשה ב־PR נפרד.

הריצו <bdi dir="ltr"><code>node --check</code></bdi> לכל JavaScript ששונה והוסיפו בדיקת <bdi dir="ltr"><code>tests/*.spec.js</code></bdi>
לכל שינוי התנהגות.

[פתיחת Issue](https://github.com/msupino/NavigationApp/issues)

</div>
