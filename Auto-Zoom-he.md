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
| **חזרת המעקב** אחרי הזזה ידנית (<bdi dir="ltr"><code>followResumeMs</code></bdi>, 5 שניות) | ממרכזת בלבד. הזום לא נוגעים בו. |

התחום תלוי במקום שבו המטוס נמצא:

| | הקרוב ביותר (רצפה) | הרחב ביותר (תקרה) |
| --- | --- | --- |
| בתוך מרחב בקרה (CTR) | <bdi dir="ltr"><code>followZoomCtrFloor</code></bdi> **12** | <bdi dir="ltr"><code>followZoomCtrCeiling</code></bdi> **15** |
| בכל מקום אחר | <bdi dir="ltr"><code>followZoomFloor</code></bdi> **10** | <bdi dir="ltr"><code>followZoomCeiling</code></bdi> **14** |

ב-CTR השאלות הן קרובות — איזו נקודת דיווח, איזה מסלול, איפה התעבורה — ותצוגה של 40 מייל אינה
עונה על אף אחת מהן. בדרך ההפך.

זו **הצמדה, לא קביעה**: זום שכבר נמצא בתוך התחום הוא בחירה מכוונת כמה מפה לראות, והוא נשאר.
השאלה אם אתם בתוך CTR נענית מגאומטריית המרחב האווירי, ולא מכך ש*שכבת* המרחב האווירי דלוקה.

כדאי לדעת: בזום 15 מחוץ ל-CTR, הפעלה מחדש של המעקב תמשוך אתכם החוצה ל-14, כי 15 גבוה מהתקרה
שמחוץ ל-CTR. בתוך CTR אותו זום יישאר. אם אתם טסים ב-15, העלו את <bdi dir="ltr"><code>followZoomCeiling</code></bdi>.

**תחום הפוך** (רצפה גבוהה מהתקרה) אינו משנה דבר — הוא נחשב "לא תחום", כדי שטעות הקלדה לא
תמסגר את המפה למשהו שרירותי. רצפה ותקרה זהות כופות זום אחד מדויק. 6 / 18 בשני הזוגות מכבות
את המסגור לגמרי.

## התאמת משהו לתצוגה

כל אלה הן *פעולות שאתם עושים*, וכולן מגבילות כמה אפשר להתקרב — נקודה בודדת או שטח זעיר היו
אחרת מזנקים לזום המרבי ומאבדים כל הקשר.

| פעולה | זום מרבי | ריווח | ועוד |
| --- | --- | --- | --- |
| **התאמת מסלול** | <bdi dir="ltr"><code>fitRouteMaxZoom</code></bdi> 11 | <bdi dir="ltr"><code>fitRoutePaddingPx</code></bdi> 70 | בלי מסלול: <bdi dir="ltr"><code>fitRouteEmptyZoom</code></bdi> 9 בתצוגת ברירת המחדל |
| **הצגת נוטאם על המפה** | <bdi dir="ltr"><code>fitNotamMaxZoom</code></bdi> 11 | <bdi dir="ltr"><code>fitNotamPaddingPx</code></bdi> 80 | נוטאם של נקודה אחת לא יתרחק מעבר ל-<bdi dir="ltr"><code>fitNotamPointZoom</code></bdi> 10 |
| **הצגת מסלול GPS מוקלט** | <bdi dir="ltr"><code>fitTrackMaxZoom</code></bdi> 13 | <bdi dir="ltr"><code>fitTrackPaddingPx</code></bdi> 60 | מסלול של נקודה אחת: <bdi dir="ltr"><code>fitTrackPointZoom</code></bdi> 12 |
| **פתיחת שכבת מפת IFR** | <bdi dir="ltr"><code>fitPlateMaxZoom</code></bdi> 13 | <bdi dir="ltr"><code>fitPlatePaddingPx</code></bdi> 24 | מדולג לגמרי כשמיקום פעיל — ראו למטה |
| **קפיצה לזוג גבהים** | <bdi dir="ltr"><code>fitAltPairMaxZoom</code></bdi> 12 | <bdi dir="ltr"><code>fitAltPairPaddingPx</code></bdi> 80 | |
| **קפיצה לאזור LSA** | <bdi dir="ltr"><code>fitAreaMaxZoom</code></bdi> 12 | <bdi dir="ltr"><code>fitAreaPaddingPx</code></bdi> 40 | |
| **התאמת תיבת מטרים** (מיקום גאוגרפי) | — | <bdi dir="ltr"><code>fitBoxPaddingPx</code></bdi> 30 | |

**מיקום חי גובר.** פתיחת שכבת מפה *אינה* מזיזה את המפה כשמיקום או הקלטה פעילים: המפה מראה איפה
אתם, וזה גובר על מסגור של מפה.

## זום שאינו של המפה

לשתי חלוניות יש זום משלהן, ללא קשר למפה:

- **תצוגת הלוויין** בפאנל השדה — <bdi dir="ltr"><code>satellitePreviewZoom</code></bdi> 16, ו-<bdi dir="ltr"><code>satelliteExpandedZoom</code></bdi> 17
  כשהיא נפתחת. המחוון תחום בין <bdi dir="ltr"><code>satelliteMinZoom</code></bdi> 13 ל-<bdi dir="ltr"><code>satelliteMaxZoom</code></bdi> 18.
- **זכוכית המגדלת** — <bdi dir="ltr"><code>magBaselineZoom</code></bdi> 12 הוא הזום שביחס אליו נמדדת ההגדלה.

## זום ידני

- **הקשה כפולה** מקרבת בצעד אחד. מעל רכיב של המסלול — נקודה, רגל, בועת תדר — היישום לוקח את
  המחווה ומבצע את הזום בעצמו, כי השארתה לדפדפן הייתה מפעילה גם את מפצל הרגל וחותכת את המסלול
  לשניים.
- **הפעלה ראשונה** נפתחת ב-<bdi dir="ltr"><code>defaultViewZoom</code></bdi> 11.
- **הדפסה** יכולה להזיז מעט את הזום המותאם: <bdi dir="ltr"><code>a3FitZoomOffset</code></bdi> / <bdi dir="ltr"><code>a4FitZoomOffset</code></bdi>, שניהם 0
  כברירת מחדל.
- המפות מפורסמות עד זום טבעי מרבי (z13 ל-CVFR); מעבר לו היישום **מותח** את אותם אריחים במקום
  להציג ריק. ראו [שכבות מפה](Map-Layers-he).

## ראו גם

- [המפה](The-Map-he#עמודת-הכפתורים-פינה-תחתונה) — מתג המעקב עצמו
- [פאנל הכוונון](Tuning-Panel-he) — היכן המפתחות האלה יושבים ואיך ה-gist עוקף אותם
- [שכבות מפה](Map-Layers-he) — זום טבעי וייצוא

</div>
