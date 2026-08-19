<div dir="rtl">


🇬🇧 [English](Bilingual-UI)

# ממשק דו-לשוני

NavAid מגיע עם ממשק **עברית** (ימין-לשמאל) ו**אנגלית** מלאים. החליפו באמצעות בורר השפות
בסרגל הכלים (🌐).

![NavAid באנגלית](img/01-overview-en.jpg)

אותה אפליקציה בעברית (RTL):

![ממשק NavAid בעברית](img/02-overview-he.jpg)

## איך השפה נבחרת

הבחירה מתבצעת בכל טעינת עמוד, לפי הסדר:

1. `?lang=he` או `?lang=en` בכתובת, **אחרת**
2. `navaid.lang` ב-`localStorage`, **אחרת**
3. ברירת מחדל: אנגלית.

לאחר הבחירה האתחול מגדיר את `<html lang>` ו-`<html dir>`, שומר את הבחירה ב-`localStorage`,
ומוסיף `?lang=…` לכתובת — כך שהשפה שנבחרה ניתנת לשיתוף בקישור.

## איפה המחרוזות

- `docs/i18n/he/strings.js` — דריסות בעברית.
- `docs/i18n/en/strings.js` — ריק (`window.S = {}`); ברירת המחדל האנגלית מוגדרת בתוך
  `docs/app/core.js`.

קובץ הלוקאל נטען ראשון, ואז `core.js` ממזג תחתיו את ברירות המחדל האנגליות
(`window.S = Object.assign({ …ברירות מחדל… }, window.S || {})`) — כך שמפתח כמו `tbAddWp`
מקבל את ערך הלוקאל אם קיים, ואחרת את האנגלית. ה-HTML משתמש בתכונות
`data-i18n="key"` / `data-i18n-title="key"` / `data-i18n-placeholder="key"`, ומעבר אתחול
קצר עובר על ה-DOM וממלא טקסט / כותרת / placeholder מתוך `S`.

הוספת מחרוזת מתורגמת חדשה דורשת:

1. רשומה חדשה ב-`docs/app/core.js` (ברירת המחדל האנגלית), ואם היא מתורגמת — דריסה
   ב-`docs/i18n/he/strings.js`.
2. `data-i18n="newKey"` על האלמנט.
3. אין צורך לעדכן ידנית את סימון ה-cache ב-`docs/index.html` עבור שינויי קוד: הפריסה
   מחליפה את ה-`?v=` המשותף ב-SHA הקצר של הענף. גרסאות של קובצי נתונים, כמו
   `airfields.json?v=N`, עדיין מעודכנות ידנית כשהנתונים משתנים.

## טיפול ב-RTL

- `<html dir="rtl">` מוגדר כשהעברית פעילה.
- סרגל הכלים מחליף את הידית ואת אייקון הכיווץ באמצעות תכונות CSS לוגיות
  (`inline-start` / `inline-end`).
- לעברית יש עמוד כניסה ב-`docs/he/index.html` שמפנה ל-`/?lang=he`, כדי לשמור כתובת עברית
  יציבה שניתנת לאינדוקס.

## שמות עצמים

כל 172 נקודות הדיווח נושאות שדות `name`, `en` (אנגלית) ו-`he` (עברית). תג המפה מוצג בשפת
הממשק; תיבת החיפוש מתאימה לשתי השפות ומציגה `ראשי / חלופי`.

שדות התעופה נושאים `name` (ICAO), `he` ו-`en`. החיפוש מתאים לשלושתם, ותווית הסמן מציגה את
קוד ה-ICAO יחד עם השם בשפת הממשק.

## מחרוזות של דפיות שדה

מציג הדפיות מוסיף את מפתחות ה-i18n הבאים (ברירות מחדל אנגליות ב-`docs/app/core.js`,
דריסות עברית ב-`docs/i18n/he/strings.js`):

| מפתח | אנגלית | עברית |
| --- | --- | --- |
| `plates` | Charts | דפיות |
| `plateCategoryApproach` | Approach | גישה |
| `plateCategorySid` | SID | SID |
| `plateCategoryStar` | STAR | STAR |
| `plateCategoryGround` | Ground | קרקע |
| `plateCategoryVfr` | VFR / Airport | VFR / שדה תעופה |
| `plateCategoryOther` | Other | אחר |
| `plateOpen` | Open | פתח |
| `plateDownload` | Download | הורד |
| `plateOpenTab` | Open in new tab | פתח בלשונית חדשה |
| `plateClose` | Close | סגור |
| `platesNone` | No charts available — see official AIP | אין דפיות — ראה AIP הרשמי |
| `plateLoadError` | Failed to load chart. | טעינת הדפית נכשלה. |
| `plateAttribution` | Charts © Israel CAAI / Ministry of Transport | מפות © רשות התעופה האזרחית / משרד התחבורה — מפורסם ב-AIP |

## הערות למתרגמים

- כפתורי הסרגל והכותרות שלהם גלויים למשתמש ונבדקים: בחרו את הניסוח הטבעי הקצר ביותר —
  הסרגל צר.
- מחרוזות החלונית למידע נוסף גלויות אף הן ובשימוש תכוף.
- "Mag var" הוא מונח תעופתי — בעברית **"נטייה מגנטית"**; אין להמציא מונח.
- "CVFR" נשאר כפי שהוא בשתי השפות (ראשי תיבות מוכרים בינלאומית).
- שמות מותג כמו `GitHub` ו-`Wiki` נשארים באנגלית גם בממשק העברי.

## SEO

- העמוד חושף חלופות `hreflang` עבור `he`, `en` ו-`x-default`, כך שמנועי חיפוש מפנים כל
  משתמש לשפה הנכונה.
- כותרת העמוד נכתבת מחדש לגרסה מתורגמת בעת החלפת שפה; תגי meta description / OG יבואו
  בהמשך (ראו מפת הדרכים ל-SEO).

</div>
