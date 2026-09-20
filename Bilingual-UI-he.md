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

1. <bdi dir="ltr"><code>?lang=he</code></bdi> או <bdi dir="ltr"><code>?lang=en</code></bdi> בכתובת, **אחרת**
2. **עברית** — NavAid משמש לטיסה במרחב האווירי הישראלי, ורוב מי שפותח אותו קורא בעברית.

זה כל הכלל. **השפה אינה נזכרת.** כתובת נקייה <bdi dir="ltr"><code>navaid.supino.org</code></bdi> היא עברית בכל פעם, לא רק
בראשונה, ואנגלית היא בחירה שהכתובת נושאת — הבורר בסרגל הכלים, בורר השפה שבהודעת הבטיחות וכל
קישור שמשתפים מתוך האפליקציה קובעים אותה.

מה שהוחלף הוא <bdi dir="ltr"><code>navaid.lang</code></bdi> שמור: הוא גרם לכתובת נקייה להיות דבר אחר בכל מכשיר, ולכן "תפתח את
navaid.supino.org" הפכה לשאלה שאי אפשר לענות עליה — גם עבור מי שמדריך טייס בקשר. מפתח שנשאר
מגרסה ישנה יותר מתעלמים ממנו.

שני מקומות נוספים נושאים את אותה החלטה:

- **להודעת הבטיחות** יש בורר שפה משלה, כי היא הדבר הראשון על המסך והבורר של סרגל הכלים נמצא
  מאחוריה. מה שנבחר בה הוא שפת האפליקציה, לא של ההודעה. ראו [הודעת הבטיחות](Safety-Notice-he).
- **אודות, פרטיות ותנאי שימוש** מזהים שפה בדיוק באותה דרך — <bdi dir="ltr"><code>?lang</code></bdi>, אחרת עברית — ואינם שומרים
  דבר גם הם. בעבר הם נפלו לאנגלית *ושמרו את הנפילה הזאת*, ולכן פתיחת תנאי השימוש לפני המתכנן
  הפכה את כל האפליקציה לאנגלית.

האתחול מגדיר את <bdi dir="ltr"><code>&lt;html lang&gt;</code></bdi> ו-<bdi dir="ltr"><code>&lt;html dir&gt;</code></bdi> עוד לפני גיליון הסגנון, וכותב <bdi dir="ltr"><code>?lang=…</code></bdi> לכתובת —
כך שהשפה שעל המסך היא השפה שבקישור שמעתיקים.

## איפה המחרוזות

- <bdi dir="ltr"><code>docs/i18n/he/strings.js</code></bdi> — דריסות בעברית.
- <bdi dir="ltr"><code>docs/i18n/en/strings.js</code></bdi> — ריק (<bdi dir="ltr"><code>window.S = {}</code></bdi>); ברירת המחדל האנגלית מוגדרת בתוך
  <bdi dir="ltr"><code>docs/app/core.js</code></bdi>.

קובץ הלוקאל נטען ראשון, ואז <bdi dir="ltr"><code>core.js</code></bdi> ממזג תחתיו את ברירות המחדל האנגליות
(`window.S = Object.assign({ …ברירות מחדל… }, window.S || {})`) — כך שמפתח כמו <bdi dir="ltr"><code>tbAddWp</code></bdi>
מקבל את ערך הלוקאל אם קיים, ואחרת את האנגלית. ה-HTML משתמש בתכונות
<bdi dir="ltr"><code>data-i18n="key"</code></bdi> / <bdi dir="ltr"><code>data-i18n-title="key"</code></bdi> / <bdi dir="ltr"><code>data-i18n-placeholder="key"</code></bdi>, ומעבר אתחול
קצר עובר על ה-DOM וממלא טקסט / כותרת / placeholder מתוך <bdi dir="ltr"><code>S</code></bdi>.

הוספת מחרוזת מתורגמת חדשה דורשת:

1. רשומה חדשה ב-<bdi dir="ltr"><code>docs/app/core.js</code></bdi> (ברירת המחדל האנגלית), ואם היא מתורגמת — דריסה
   ב-<bdi dir="ltr"><code>docs/i18n/he/strings.js</code></bdi>.
2. <bdi dir="ltr"><code>data-i18n="newKey"</code></bdi> על האלמנט.
3. אין לעדכן ערכי cache רק לצורך פריסה. ב־<bdi dir="ltr"><code>docs/index.html</code></bdi> נשאר הערך
   המפורש <bdi dir="ltr"><code>?v=src</code></bdi>; כתובות נתונים בקובצי app/i18n שומרות על ערך המקור הקיים.
   תהליך הפריסה מחליף את שני הסוגים ב-SHA הקצר של הענף.

## טיפול ב-RTL

- <bdi dir="ltr"><code>&lt;html dir="rtl"&gt;</code></bdi> מוגדר כשהעברית פעילה.
- סרגל הכלים מחליף את הידית ואת אייקון הכיווץ באמצעות תכונות CSS לוגיות
  (<bdi dir="ltr"><code>inline-start</code></bdi> / <bdi dir="ltr"><code>inline-end</code></bdi>).
- לעברית יש עמוד כניסה ב-<bdi dir="ltr"><code>docs/he/index.html</code></bdi> שמפנה ל-<bdi dir="ltr"><code>/?lang=he</code></bdi>, כדי לשמור כתובת עברית
  יציבה שניתנת לאינדוקס.

## שמות עצמים

בגרף CVFR יש 172 חברי שכבה; 170 נקודות הדיווח הפעילות מוצגות בשכבה ונושאות
שדות <bdi dir="ltr"><code>name</code></bdi>, ‏<bdi dir="ltr"><code>en</code></bdi> (אנגלית) ו־<bdi dir="ltr"><code>he</code></bdi> (עברית). תג המפה מוצג בשפת הממשק; תיבת החיפוש
מתאימה לשתי השפות ומציגה `ראשי / חלופי`.

שדות התעופה נושאים <bdi dir="ltr"><code>name</code></bdi> (ICAO), <bdi dir="ltr"><code>he</code></bdi> ו-<bdi dir="ltr"><code>en</code></bdi>. החיפוש מתאים לשלושתם, ותווית הסמן מציגה את
קוד ה-ICAO יחד עם השם בשפת הממשק.

## מחרוזות של דפיות שדה

מציג הדפיות מוסיף את מפתחות ה-i18n הבאים (ברירות מחדל אנגליות ב-<bdi dir="ltr"><code>docs/app/core.js</code></bdi>,
דריסות עברית ב-<bdi dir="ltr"><code>docs/i18n/he/strings.js</code></bdi>):

| מפתח | אנגלית | עברית |
| --- | --- | --- |
| <bdi dir="ltr"><code>plates</code></bdi> | Charts | דפיות |
| <bdi dir="ltr"><code>plateCategoryApproach</code></bdi> | Approach | גישה |
| <bdi dir="ltr"><code>plateCategorySid</code></bdi> | SID | SID |
| <bdi dir="ltr"><code>plateCategoryStar</code></bdi> | STAR | STAR |
| <bdi dir="ltr"><code>plateCategoryGround</code></bdi> | Ground | קרקע |
| <bdi dir="ltr"><code>plateCategoryVfr</code></bdi> | VFR / Airport | VFR / שדה תעופה |
| <bdi dir="ltr"><code>plateCategoryOther</code></bdi> | Other | אחר |
| <bdi dir="ltr"><code>plateOpen</code></bdi> | Open | פתח |
| <bdi dir="ltr"><code>plateDownload</code></bdi> | Download | הורד |
| <bdi dir="ltr"><code>plateOpenTab</code></bdi> | Open in new tab | פתח בלשונית חדשה |
| <bdi dir="ltr"><code>plateClose</code></bdi> | Close | סגור |
| <bdi dir="ltr"><code>platesNone</code></bdi> | No charts available — see official AIP | אין דפיות — ראה AIP הרשמי |
| <bdi dir="ltr"><code>plateLoadError</code></bdi> | Failed to load chart. | טעינת הדפית נכשלה. |
| <bdi dir="ltr"><code>plateAttribution</code></bdi> | Charts © Israel CAAI / Ministry of Transport | מפות © רשות התעופה האזרחית / משרד התחבורה — מפורסם ב-AIP |

## הערות למתרגמים

- כפתורי הסרגל והכותרות שלהם גלויים למשתמש ונבדקים: בחרו את הניסוח הטבעי הקצר ביותר —
  הסרגל צר.
- מחרוזות החלונית למידע נוסף גלויות אף הן ובשימוש תכוף.
- "Mag var" הוא מונח תעופתי — בעברית **"נטייה מגנטית"**; אין להמציא מונח.
- "CVFR" נשאר כפי שהוא בשתי השפות (ראשי תיבות מוכרים בינלאומית).
- שמות מותג כמו <bdi dir="ltr"><code>GitHub</code></bdi> ו-<bdi dir="ltr"><code>Wiki</code></bdi> נשארים באנגלית גם בממשק העברי.

## SEO

- העמוד חושף חלופות <bdi dir="ltr"><code>hreflang</code></bdi> עבור <bdi dir="ltr"><code>he</code></bdi>, <bdi dir="ltr"><code>en</code></bdi> ו-<bdi dir="ltr"><code>x-default</code></bdi>, כך שמנועי חיפוש מפנים כל
  משתמש לשפה הנכונה.
- כותרת העמוד נכתבת מחדש לגרסה מתורגמת בעת החלפת שפה; תגי meta description / OG יבואו
  בהמשך (ראו מפת הדרכים ל-SEO).

</div>
