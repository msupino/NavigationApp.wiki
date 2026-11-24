<div dir="rtl">

🇬🇧 [English](Auto-Zoom)

# זום אוטומטי

כל מקום שבו NavAid משנה עבורכם את רמת הזום, מה מפעיל אותו, ואיזה מפתח gist שולט בו. שום דבר
כאן אינו משנה את הזום בזמן שאתם פשוט טסים ומסתכלים על המפה — כל אחד קשור לפעולה.

## מעקב אחרי המטוס

הזום האוטומטי היחיד שקורה בלי שתלחצו על משהו במפה.

| מתי | מה קורה |
| --- | --- |
| **הקליטה הראשונה** — מיקום או הקלטה מוצאים אתכם | ממרכז על המטוס **וגם** מצמיד את הזום לתחום טיסה |
| **הפעלת מתג המעקב** | אותו דבר: מירכוז והצמדה |
| **כל קליטה נוספת בזמן מעקב** | ממרכזת בלבד. **הזום נשאר בדיוק כפי שקבעתם.** |
| **חזרת המעקב** אחרי הזזה ידנית (<span dir="ltr"><code>followResumeMs</code></span>, 5 שניות) | ממרכזת בלבד. הזום לא נוגעים בו. |

התחום תלוי במקום שבו המטוס נמצא:

| | הקרוב ביותר (רצפה) | הרחב ביותר (תקרה) |
| --- | --- | --- |
| בתוך מרחב בקרה (CTR) | <span dir="ltr"><code>followZoomCtrFloor</code></span> **12** | <span dir="ltr"><code>followZoomCtrCeiling</code></span> **15** |
| בכל מקום אחר | <span dir="ltr"><code>followZoomFloor</code></span> **10** | <span dir="ltr"><code>followZoomCeiling</code></span> **14** |

ב-CTR השאלות הן קרובות — איזו נקודת דיווח, איזה מסלול, איפה התעבורה — ותצוגה של 40 מייל אינה
עונה על אף אחת מהן. בדרך ההפך.

זו **הצמדה, לא קביעה**: זום שכבר נמצא בתוך התחום הוא בחירה מכוונת כמה מפה לראות, והוא נשאר.
השאלה אם אתם בתוך CTR נענית מגאומטריית המרחב האווירי, ולא מכך ש*שכבת* המרחב האווירי דלוקה.

כדאי לדעת: בזום 15 מחוץ ל-CTR, הפעלה מחדש של המעקב תמשוך אתכם החוצה ל-14, כי 15 גבוה מהתקרה
שמחוץ ל-CTR. בתוך CTR אותו זום יישאר. אם אתם טסים ב-15, העלו את <span dir="ltr"><code>followZoomCeiling</code></span>.

**תחום הפוך** (רצפה גבוהה מהתקרה) אינו משנה דבר — הוא נחשב "לא תחום", כדי שטעות הקלדה לא
תמסגר את המפה למשהו שרירותי. רצפה ותקרה זהות כופות זום אחד מדויק. 6 / 18 בשני הזוגות מכבות
את המסגור לגמרי.

## התאמת משהו לתצוגה

כל אלה הן *פעולות שאתם עושים*, וכולן מגבילות כמה אפשר להתקרב — נקודה בודדת או שטח זעיר היו
אחרת מזנקים לזום המרבי ומאבדים כל הקשר.

| פעולה | זום מרבי | ריווח | ועוד |
| --- | --- | --- | --- |
| **התאמת מסלול** | <span dir="ltr"><code>fitRouteMaxZoom</code></span> 11 | <span dir="ltr"><code>fitRoutePaddingPx</code></span> 70 | בלי מסלול: <span dir="ltr"><code>fitRouteEmptyZoom</code></span> 9 בתצוגת ברירת המחדל |
| **הצגת נוטאם על המפה** | <span dir="ltr"><code>fitNotamMaxZoom</code></span> 11 | <span dir="ltr"><code>fitNotamPaddingPx</code></span> 80 | נוטאם של נקודה אחת לא יתרחק מעבר ל-<span dir="ltr"><code>fitNotamPointZoom</code></span> 10 |
| **הצגת מסלול GPS מוקלט** | <span dir="ltr"><code>fitTrackMaxZoom</code></span> 13 | <span dir="ltr"><code>fitTrackPaddingPx</code></span> 60 | מסלול של נקודה אחת: <span dir="ltr"><code>fitTrackPointZoom</code></span> 12 |
| **פתיחת שכבת מפת IFR** | <span dir="ltr"><code>fitPlateMaxZoom</code></span> 13 | <span dir="ltr"><code>fitPlatePaddingPx</code></span> 24 | מדולג לגמרי כשמיקום פעיל — ראו למטה |
| **קפיצה לזוג גבהים** | <span dir="ltr"><code>fitAltPairMaxZoom</code></span> 12 | <span dir="ltr"><code>fitAltPairPaddingPx</code></span> 80 | |
| **קפיצה לאזור LSA** | <span dir="ltr"><code>fitAreaMaxZoom</code></span> 12 | <span dir="ltr"><code>fitAreaPaddingPx</code></span> 40 | |
| **התאמת תיבת מטרים** (מיקום גאוגרפי) | — | <span dir="ltr"><code>fitBoxPaddingPx</code></span> 30 | |

**מיקום חי גובר.** פתיחת שכבת מפה *אינה* מזיזה את המפה כשמיקום או הקלטה פעילים: המפה מראה איפה
אתם, וזה גובר על מסגור של מפה.

## זום שאינו של המפה

לשתי חלוניות יש זום משלהן, ללא קשר למפה:

- **תצוגת הלוויין** בפאנל השדה — <span dir="ltr"><code>satellitePreviewZoom</code></span> 16, ו-<span dir="ltr"><code>satelliteExpandedZoom</code></span> 17
  כשהיא נפתחת. המחוון תחום בין <span dir="ltr"><code>satelliteMinZoom</code></span> 13 ל-<span dir="ltr"><code>satelliteMaxZoom</code></span> 18.
  בשכבת מפה (CVFR, ניווט, גובה נמוך, מסוקים, נתיבי ATS) הוא נעצר ברזולוציה של המפה עצמה ועוד
  <span dir="ltr"><code>satelliteChartOverscale</code></span> רמה אחת, ונפתח שם. מפת נתיבי ATS היא תמונה אחת, ולכן לרזולוציה
  שלה הגדרה נפרדת: <span dir="ltr"><code>satelliteAtsNativeZoom</code></span> 10 (התצוגה נעצרת אפוא ב-11).
- **זכוכית המגדלת** — <span dir="ltr"><code>magBaselineZoom</code></span> 12 הוא הזום שביחס אליו נמדדת ההגדלה.

## זום ידני

- **הקשה כפולה** מקרבת בצעד אחד. מעל רכיב של המסלול — נקודה, רגל, בועת תדר — היישום לוקח את
  המחווה ומבצע את הזום בעצמו, כי השארתה לדפדפן הייתה מפעילה גם את מפצל הרגל וחותכת את המסלול
  לשניים.
- **הפעלה ראשונה** נפתחת ב-<span dir="ltr"><code>defaultViewZoom</code></span> 11.
- **הדפסה** יכולה להזיז מעט את הזום המותאם: <span dir="ltr"><code>a3FitZoomOffset</code></span> / <span dir="ltr"><code>a4FitZoomOffset</code></span>, שניהם 0
  כברירת מחדל.
- המפות מפורסמות עד זום טבעי מרבי (z13 ל-CVFR); מעבר לו היישום **מותח** את אותם אריחים במקום
  להציג ריק. ראו [שכבות מפה](Map-Layers-he).

## ראו גם

- [המפה](The-Map-he#עמודת-הכפתורים-פינה-תחתונה) — מתג המעקב עצמו
- [פאנל הכוונון](Tuning-Panel-he) — היכן המפתחות האלה יושבים ואיך ה-gist עוקף אותם
- [שכבות מפה](Map-Layers-he) — זום טבעי וייצוא

</div>
