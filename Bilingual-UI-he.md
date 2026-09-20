<div dir="rtl">


🇬🇧 [English](Bilingual-UI)

# ממשק דו-לשוני

NavAid מגיע עם ממשק **עברית** (ימין-לשמאל) ו**אנגלית** מלאים. החליפו באמצעות בורר השפות
בסרגל הכלים (🌐).

![NavAid באנגלית](img/01-overview-en.jpg)

אותה אפליקציה בעברית (RTL):

![ממשק NavAid בעברית](img/02-overview-he.jpg)

## איך השפה נבחרת

הבחירה מתבצעת בכל טעינת עמוד, והיא קצרה:

1. <span dir="ltr"><code>?lang=he</code></span> או <span dir="ltr"><code>?lang=en</code></span> בכתובת, **אחרת**
2. **עברית** — NavAid משמש לטיסה במרחב האווירי הישראלי, ורוב מי שפותח אותו קורא בעברית.

זה כל הכלל. **השפה אינה נזכרת.** כתובת נקייה <span dir="ltr"><code>navaid.supino.org</code></span> היא עברית בכל פעם, לא רק
בראשונה, ואנגלית היא בחירה שהכתובת נושאת — הבורר בסרגל הכלים, בורר השפה שבהודעת הבטיחות וכל
קישור שמשתפים מתוך האפליקציה קובעים אותה.

מה שהוחלף הוא <span dir="ltr"><code>navaid.lang</code></span> שמור: הוא גרם לכתובת נקייה להיות דבר אחר בכל מכשיר, ולכן "תפתח את
navaid.supino.org" הפכה לשאלה שאי אפשר לענות עליה — גם עבור מי שמדריך טייס בקשר. מפתח שנשאר
מגרסה ישנה יותר מתעלמים ממנו.

שני מקומות נוספים נושאים את אותה החלטה:

- **להודעת הבטיחות** יש בורר שפה משלה, כי היא הדבר הראשון על המסך והבורר של סרגל הכלים נמצא
  מאחוריה. מה שנבחר בה הוא שפת האפליקציה, לא של ההודעה. ראו [הודעת הבטיחות](Safety-Notice-he).
- **אודות, פרטיות ותנאי שימוש** מזהים שפה בדיוק באותה דרך — <span dir="ltr"><code>?lang</code></span>, אחרת עברית — ואינם שומרים
  דבר גם הם. בעבר הם נפלו לאנגלית *ושמרו את הנפילה הזאת*, ולכן פתיחת תנאי השימוש לפני המתכנן
  הפכה את כל האפליקציה לאנגלית.

האתחול מגדיר את <span dir="ltr"><code>&lt;html lang&gt;</code></span> ו-<span dir="ltr"><code>&lt;html dir&gt;</code></span> עוד לפני גיליון הסגנון, וכותב <span dir="ltr"><code>?lang=…</code></span> לכתובת —
כך שהשפה שעל המסך היא השפה שבקישור שמעתיקים.

## איפה המחרוזות

- <span dir="ltr"><code>docs/i18n/he/strings.js</code></span> — דריסות בעברית.
- <span dir="ltr"><code>docs/i18n/en/strings.js</code></span> — ריק (<span dir="ltr"><code>window.S = {}</code></span>); ברירת המחדל האנגלית מוגדרת בתוך
  <span dir="ltr"><code>docs/app/core.js</code></span>.

קובץ הלוקאל נטען ראשון, ואז <span dir="ltr"><code>core.js</code></span> ממזג תחתיו את ברירות המחדל האנגליות
(`window.S = Object.assign({ …ברירות מחדל… }, window.S || {})`) — כך שמפתח כמו <span dir="ltr"><code>tbAddWp</code></span>
מקבל את ערך הלוקאל אם קיים, ואחרת את האנגלית. ה-HTML משתמש בתכונות
<span dir="ltr"><code>data-i18n="key"</code></span> / <span dir="ltr"><code>data-i18n-title="key"</code></span> / <span dir="ltr"><code>data-i18n-placeholder="key"</code></span>, ומעבר אתחול
קצר עובר על ה-DOM וממלא טקסט / כותרת / placeholder מתוך <span dir="ltr"><code>S</code></span>.

הוספת מחרוזת מתורגמת חדשה דורשת:

1. רשומה חדשה ב-<span dir="ltr"><code>docs/app/core.js</code></span> (ברירת המחדל האנגלית), ואם היא מתורגמת — דריסה
   ב-<span dir="ltr"><code>docs/i18n/he/strings.js</code></span>.
2. <span dir="ltr"><code>data-i18n="newKey"</code></span> על האלמנט.
3. אין לעדכן ערכי cache רק לצורך פריסה. ב־<span dir="ltr"><code>docs/index.html</code></span> נשאר הערך
   המפורש <span dir="ltr"><code>?v=src</code></span>; כתובות נתונים בקובצי app/i18n שומרות על ערך המקור הקיים.
   תהליך הפריסה מחליף את שני הסוגים ב-SHA הקצר של הענף.

## טיפול ב-RTL

- <span dir="ltr"><code>&lt;html dir="rtl"&gt;</code></span> מוגדר כשהעברית פעילה.
- סרגל הכלים מחליף את הידית ואת אייקון הכיווץ באמצעות תכונות CSS לוגיות
  (<span dir="ltr"><code>inline-start</code></span> / <span dir="ltr"><code>inline-end</code></span>).
- לעברית יש עמוד כניסה ב-<span dir="ltr"><code>docs/he/index.html</code></span> שמפנה ל-<span dir="ltr"><code>/?lang=he</code></span>, כדי לשמור כתובת עברית
  יציבה שניתנת לאינדוקס.

## שמות עצמים

בגרף CVFR יש 172 חברי שכבה; 170 נקודות הדיווח הפעילות מוצגות בשכבה ונושאות
שדות <span dir="ltr"><code>name</code></span>, ‏<span dir="ltr"><code>en</code></span> (אנגלית) ו־<span dir="ltr"><code>he</code></span> (עברית). תג המפה מוצג בשפת הממשק; תיבת החיפוש
מתאימה לשתי השפות ומציגה `ראשי / חלופי`.

שדות התעופה נושאים <span dir="ltr"><code>name</code></span> (ICAO), <span dir="ltr"><code>he</code></span> ו-<span dir="ltr"><code>en</code></span>. החיפוש מתאים לשלושתם, ותווית הסמן מציגה את
קוד ה-ICAO יחד עם השם בשפת הממשק.

## מחרוזות של דפיות שדה

מציג הדפיות מוסיף את מפתחות ה-i18n הבאים (ברירות מחדל אנגליות ב-<span dir="ltr"><code>docs/app/core.js</code></span>,
דריסות עברית ב-<span dir="ltr"><code>docs/i18n/he/strings.js</code></span>):

| מפתח | אנגלית | עברית |
| --- | --- | --- |
| <span dir="ltr"><code>plates</code></span> | Charts | דפיות |
| <span dir="ltr"><code>plateCategoryApproach</code></span> | Approach | גישה |
| <span dir="ltr"><code>plateCategorySid</code></span> | SID | SID |
| <span dir="ltr"><code>plateCategoryStar</code></span> | STAR | STAR |
| <span dir="ltr"><code>plateCategoryGround</code></span> | Ground | קרקע |
| <span dir="ltr"><code>plateCategoryVfr</code></span> | VFR / Airport | VFR / שדה תעופה |
| <span dir="ltr"><code>plateCategoryOther</code></span> | Other | אחר |
| <span dir="ltr"><code>plateOpen</code></span> | Open | פתח |
| <span dir="ltr"><code>plateDownload</code></span> | Download | הורד |
| <span dir="ltr"><code>plateOpenTab</code></span> | Open in new tab | פתח בלשונית חדשה |
| <span dir="ltr"><code>plateClose</code></span> | Close | סגור |
| <span dir="ltr"><code>platesNone</code></span> | No charts available — see official AIP | אין דפיות — ראה AIP הרשמי |
| <span dir="ltr"><code>plateLoadError</code></span> | Failed to load chart. | טעינת הדפית נכשלה. |
| <span dir="ltr"><code>plateAttribution</code></span> | Charts © Israel CAAI / Ministry of Transport | מפות © רשות התעופה האזרחית / משרד התחבורה — מפורסם ב-AIP |

## הערות למתרגמים

- כפתורי הסרגל והכותרות שלהם גלויים למשתמש ונבדקים: בחרו את הניסוח הטבעי הקצר ביותר —
  הסרגל צר.
- מחרוזות החלונית למידע נוסף גלויות אף הן ובשימוש תכוף.
- "Mag var" הוא מונח תעופתי — בעברית **"נטייה מגנטית"**; אין להמציא מונח.
- "CVFR" נשאר כפי שהוא בשתי השפות (ראשי תיבות מוכרים בינלאומית).
- שמות מותג כמו <span dir="ltr"><code>GitHub</code></span> ו-<span dir="ltr"><code>Wiki</code></span> נשארים באנגלית גם בממשק העברי.

## SEO

- העמוד חושף חלופות <span dir="ltr"><code>hreflang</code></span> עבור <span dir="ltr"><code>he</code></span>, <span dir="ltr"><code>en</code></span> ו-<span dir="ltr"><code>x-default</code></span>, כך שמנועי חיפוש מפנים כל
  משתמש לשפה הנכונה.
- כותרת העמוד נכתבת מחדש לגרסה מתורגמת בעת החלפת שפה; תגי meta description / OG יבואו
  בהמשך (ראו מפת הדרכים ל-SEO).

</div>
