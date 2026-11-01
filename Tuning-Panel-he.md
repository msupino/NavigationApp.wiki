<div dir="rtl">

🇬🇧 [English](Tuning-Panel)

# פאנל הכוונון

ל-NavAid יש **פאנל כוונון** נסתר שחושף כל קבוע ציור — עוביי קווים, גאומטריית עפיפונים (kites), גופנים, צבעים, מקווקווי סחיפה, חצי שינוי-תדר וגדלי סמנים — כמחוונים חיים. זהו משטח למפתחים / משתמשים מתקדמים לכוונון מראה השכבה, ואז העתקת הערכים הנבחרים חזרה לברירות המחדל במקור.

## פתיחה וסגירה

הפאנל **כבוי כברירת מחדל**. מפעילים אותו דרך פרמטר בכתובת:

| כתובת | אפקט |
| --- | --- |
| <span dir="ltr"><code>?tune=1</code></span> (או רק <span dir="ltr"><code>?tune</code></span>) | פתיחת פאנל הכוונון. |
| <span dir="ltr"><code>?dev=tune</code></span> | זהה — מתג חלופי. |
| <span dir="ltr"><code>#tune</code></span> | זהה — מתג hash. |
| <span dir="ltr"><code>?tune=0</code></span> (או <span dir="ltr"><code>false</code></span> / <span dir="ltr"><code>no</code></span> / <span dir="ltr"><code>off</code></span>) | **השבתה** מפורשת (גובר על <span dir="ltr"><code>?tune</code></span> ריק). |

דוגמה: <span dir="ltr"><code>https://navaid.supino.org/?tune=1</code></span>.

הפאנל הוא חלון צף — **גוררים אותו מהכותרת** כדי למקם מחדש. מיקומו הוא הדבר היחיד שנשמר, תחת <span dir="ltr"><code>localStorage["navaid.tunePanelPos"]</code></span>.

## מה הוא שולט בו

הקבועים מקובצים לקטעים מתכווצים. כל פקד עורך קבוע אחד ומצייר מחדש את המפה מיד. הקטגוריות כוללות:

- **קווי מסלול** — עובי קו מסלול, עובי קו מסלול נבחר, ופיצול ההלוך-חזור:
  <span dir="ltr"><code>splitRetracedLegs</code></span> (דלוק) מצייר קטע שנטס בשני הכיוונים בשני קווים, ו-<span dir="ltr"><code>retracedLegOffsetPx</code></span>
  (5 פיקסלים) קובע את המרווח ביניהם. ראו [מסלול וקטעים](Route-and-Legs-he#סימון-קטעים-על-המפה).
- **קווי סחיפה** — זווית סחיפה, מקדם אורך, אורך/מרווח מקווקו, עובי קו.
- **עפיפון רגל (Leg kite)** — גובה, רוחב תא, אורך משולש, עובי גבול/מפריד/הילה, גדלי טקסט כיוון ותא, עוגן כיוון.
- **עפיפון זמן מצטבר** — גובה, רוחב תא, אורך משולש, גבול, גודל טקסט, וכן **הזווית ביחס לעפיפון
  הניווט** (<span dir="ltr"><code>cumKiteAngleDeg</code></span>, ברירת מחדל 180°): נמדדת סביב נקודת הציון מצד עפיפון הניווט לכיוון
  הטיסה, כך ש-0 מניח את השניים זה על זה, 90 מציב את עפיפון הזמן קדימה לאורך הקטע ו-180 מנגד.
  המרחק זהה בכל זווית, ולכן העפיפון נשאר מחוץ לעיגול נקודת הציון לכל כיוון, ועפיפון מסלול החזרה
  משקף אותו. כשמסלול החזרה מוצג נעשה שימוש ב-<span dir="ltr"><code>cumKiteAngleReturnDeg</code></span> (0: בצד של עפיפון הניווט).
- **סימוני דקות** — גופן תווית, אורך/עובי סימון זוגי/אי-זוגי (סימון הדקה הבודדת 6 פיקסלים, כדי
  שייצא מקו המסלול), היסט תווית, וצבעי ההלוך / החזור.
- **תג מרחק** — רדיוס, עובי גבול, גודל טקסט.
- **נקודות ציון** — רדיוס בסיס, גודל טקסט, מקדם ריפוד טקסט, סקאלת זום מינימלי, תוספת רדיוס לנבחר, עובי קו, וכן צבע/עובי/מרווח טבעת ה[נקודה החמה](Waypoints-and-Notes-he) והמילוי שלה (משמשים גם את <span dir="ltr"><code>?hotspots=1</code></span>).
- **שדות תעופה** — גודל הסמל, עובי קו המסלול וה־ARP, צבע המסלול, צבע פנים/הילה, גופן/היסט/הילה של תווית.
- **נקודות ניווט** — רדיוס משולש נקודת הדיווח (<span dir="ltr"><code>reportingPointRadiusPx</code></span>), עובי קו, גופן/היסט/הילה של תווית.
- **שינוי-תדר** — רדיוס/עובי טבעת, היסטי lat/lng של זנב החץ, **הזווית ביחס למסלול**
  (<span dir="ltr"><code>commCalloutAngleDeg</code></span>, ברירת מחדל 230°-, חיובי = שמאלה), מרווח התחלה/עובי/miter/הילה/אטימות של החץ, אטימות נבחר.
- **ניווט** — שינוי מגנטי, חוצץ MSA, תיקון גובה ואונדולציית גיאואיד, השהיית חידוש המעקב, גודל
  הגופן של קריאת ה-GPS, והקבועים שבטבלה למטה.
- **Graph legs review** — צבעים לשכבת הסקירה <span dir="ltr"><code>?graphlegs=1</code></span> (נתיב צבאי, טעון אישור פיקוח, סגור לפי רמז, חד־כיווני, רגיל), וכן עובי הקו, גודל ראש החץ והזום שממנו מוצגות תוויות הגובה.
- **עקבו אחריי** — האם שיתוף מיקום חי מוצע (<span dir="ltr"><code>featureFollowMe</code></span>), כתובת הממסר הציבורי, תדירות
  השידור, מתי שידור נחשב מיושן, גודל וצבע סמל המטוס אצל העוקב, כמה זמן אפשר להמשיך שיתוף שמור
  (<span dir="ltr"><code>followMeResumeHr</code></span>, 12 שעות — רק כשההתמדה כבויה), האם נשמר קישור אחד ל**מכשיר** לתמיד
  (<span dir="ltr"><code>featureFollowMePersist</code></span>, דלוק), האם מוצע כפתור **קישור חדש** (<span dir="ltr"><code>featureFollowMeNewLink</code></span>,
  דלוק) והאם מזהה אחר יוצר קישור אחר (<span dir="ltr"><code>followMeLinkPerName</code></span>, כבוי). כמו כן כמה זמן עצירה
  ממתינה לממסר לפני שהיא נעצרת מקומית (<span dir="ltr"><code>followMeStopMaxSec</code></span>, 25 שניות), האם דף רשאי לשתף בזמן
  שהוא עוקב אחרי מישהו אחר (<span dir="ltr"><code>featureFollowMeShareWhileViewing</code></span>, כבוי), וערוץ המסלול:
  <span dir="ltr"><code>featureFollowMeRoute</code></span> (דלוק), <span dir="ltr"><code>followMeRouteCompress</code></span> (gzip / deflate-raw / off),
  <span dir="ltr"><code>followMeRouteMaxKb</code></span> (64) ו-<span dir="ltr"><code>followMeRouteDebounceMs</code></span> (1500).
  ראו [עקבו אחריי](Follow-Me-he).
- **פריסת הטלפון** — רצועת הנתונים, הסרגל התחתון והמגירה הם מה שכל טלפון וטאבלט מקבל.
  <span dir="ltr"><code>featureTabletDesktop</code></span> (כבוי) נותן לטאבלט את שורת התפריט של המחשב במקום,
  <span dir="ltr"><code>featureMenubarDrag</code></span> (כבוי: שורת התפריט קבועה; דלוק מוסיף לה ידית גרירה),
  <span dir="ltr"><code>featureSearchDrag</code></span> (כבוי, ריק או חסר: כרטיס החיפוש במחשב קבוע מתחת לתפריט; רק <span dir="ltr"><code>true</code></span> מאפשר לגרור אותו, ורק אז משמש מיקום שנשמר), ו-<span dir="ltr"><code>hideMapClockWhileLive</code></span> (דלוק) מסלק את שעון ההיערכות מהמפה כשמיקום חי מניע
  אותה. ראו [פריסת הטלפון](Phone-Layout-he).
- **GPS ומכשיר** — [שורת ה-GPS](GPS-Track-Recording-he#שורת-ה-gps) (<span dir="ltr"><code>featureGpsStatus</code></span>, דלוק)
  ותוספות האנדרואיד: <span dir="ltr"><code>featureKeepAwake</code></span>, <span dir="ltr"><code>featureHaptics</code></span>, <span dir="ltr"><code>featureBrightness</code></span>,
  <span dir="ltr"><code>featureBarometer</code></span> (דלוקים); <span dir="ltr"><code>featureBatteryWarn</code></span>, <span dir="ltr"><code>featureFullscreenFlight</code></span>, <span dir="ltr"><code>featureGdl90</code></span>,
  <span dir="ltr"><code>featureBleGps</code></span> (כבויים). ברירות מחדל לטייס: <span dir="ltr"><code>defaultPressureUnit</code></span> (inHg), <span dir="ltr"><code>defaultAltSource</code></span> (gps).
- **שדה רוח** — <span dir="ltr"><code>windFieldFollowMap</code></span> (דלוק: הרשת עוקבת אחרי המפה בכל העולם; כבוי: התיבה הקבועה מעל
  ישראל) ו-<span dir="ltr"><code>windFieldMaxPoints</code></span> (200), עם <span dir="ltr"><code>windFieldGridDeg</code></span> כמרווח הצפוף ביותר. ראו
  [שכבות נוספות](Extra-Layers-he#שדה-רוח-חי).
- **CVFR לא מקוון** — <span dir="ltr"><code>offlineAutoCvfr</code></span> (שמירת כל מפת ה-CVFR במכשיר),
  <span dir="ltr"><code>offlineCvfrUnmeteredOnly</code></span>, וטווח הזומים שנשמר (7–13). ראו [לא מקוון ו-PWA](Offline-and-PWA-he).
- **חזאי כיוון חי** — החזאי המעוקל בפנייה: קצב הפנייה שמעליו הוא מתעקל והקצב המרבי שהוא מאמין
  לו, כמה הקו כולו מתעקל בפנייה
  (<span dir="ltr"><code>livePredictorTurnLineDeg</code></span>, 90° — רבע מעגל), המהירות הקרקעית שמתחתיה הוא נשאר ישר, כמה זמן נשמר קצב פנייה שנמדד,
  והחלקה.
- **סמלי מפה לפי זום** — <span dir="ltr"><code>symbolScaleSmallest</code></span> (1 = תמיד בגודל מלא; 0.3–1), <span dir="ltr"><code>symbolScaleMinZoom</code></span> (8)
  ו-<span dir="ltr"><code>symbolScaleFullZoom</code></span> (11) להתכווצות, וזומי ההסתרה לכל שכבה <span dir="ltr"><code>airfieldMinZoom</code></span>, <span dir="ltr"><code>navWpMinZoom</code></span>,
  <span dir="ltr"><code>vorMinZoom</code></span>, <span dir="ltr"><code>commChangeMinZoom</code></span> (0 = לעולם לא מוסתר) ו-<span dir="ltr"><code>activityMinZoom</code></span> (9, אזורי צניחה ונקודות
  המראה של LSA). ראו [המפה](The-Map-he#שכבות). דוגמה: <span dir="ltr"><code>symbolScaleSmallest: 0.5</code></span> לבדו הופך את זום 8 לקריא.
- **נקודת שינוי תדר** — <span dir="ltr"><code>commChangeDot</code></span> ו-<span dir="ltr"><code>commChangeDotColor</code></span>: הנקודה הסגולה של המפה על נקודת שינוי תדר.
- **גלישת GPS** — <span dir="ltr"><code>gpsGlide</code></span> (פועל), <span dir="ltr"><code>gpsGlideMinKt</code></span> (30) ו-<span dir="ltr"><code>gpsGlideMaxHz</code></span> (10): המטוס גולש בין קליטות.
- **מדידה** — <span dir="ltr"><code>measureLineColor</code></span>, <span dir="ltr"><code>measureDotFill</code></span>, <span dir="ltr"><code>measureLabelBg</code></span>, <span dir="ltr"><code>measureLabelText</code></span>.
- **תבליט העולם** — <span dir="ltr"><code>worldRelief</code></span> (שכבות בסיס, פועל): התבליט המוצל מתחת למפת העולם.
- **צבעים וגופנים** — בוררי צבע וגדלי גופן לרכיבי השכבה השונים.

כל שורה מציעה **שדה מספר** בתוספת **מחוון טווח** (או בורר צבע / שדה טקסט / תפריט נפתח לקבועים שאינם מספריים) וכפתור **↻** לאיפוס הערך הבודד לברירת המחדל במקור.

### כל ערך ציור נמצא כאן

כל צבע, עובי קו, מקף, שקיפות, גודל גופן והיסט תווית שהמפה והחלוניות שלה מציירות בהם הוא קבוע
בפאנל הזה; אף אחד מהם אינו כתוב בתוך קוד הציור. gist שלא קובע ערך מצייר את המראה המקורי, כי ברירת
המחדל של כל אחד היא הערך שהאפליקציה תמיד השתמשה בו. בדיקה, <span dir="ltr"><code>no-static-draw-values.spec.js</code></span>,
נכשלת על ערך ציור שנכתב כקבוע בקוד, ועל מפתח שהקוד קורא ואינו רשום.

## קבועי הטיסה

קבוצת **ניווט** מרכזת את מה ש[ההתראות](GPS-Track-Recording-he) והמטוס על המפה נמדדים לפיו. כל
ערך נקרא ברגע השימוש, ולכן ערך שנדחף דרך ה-gist תופס בלי טעינה מחדש:

| מפתח | ברירת מחדל | מה הוא קובע |
| --- | --- | --- |
| <span dir="ltr"><code>altToleranceFt</code></span> | 100 | כמה רחוק מהגובה המתוכנן נחשב סטייה. |
| <span dir="ltr"><code>altMaxAlertsPerLeg</code></span> | 2 | כמה התראות גובה קטע אחד רשאי להשמיע. |
| <span dir="ltr"><code>legEtaLeadSec</code></span> | 120 | כמה מוקדם מגיעה התראת הקטע הבא. |
| <span dir="ltr"><code>legCaptureNm</code></span> | 0.3 | מה נחשב "מעל" נקודת הציון (קריאת טופ). |
| <span dir="ltr"><code>driftTrackErrorDeg</code></span> | 10 | שגיאת זווית מסלול שמעליה מתריעים על סטייה. |
| <span dir="ltr"><code>driftCheckSec</code></span> | 120 | כל כמה זמן הבדיקה הזו רשאית לדבר. |
| <span dir="ltr"><code>coneUnknownSec</code></span> | 15 | כמה זמן מחוץ לכל הקטעים עד "מחוץ למסלול". |
| <span dir="ltr"><code>gpsMaxAccuracyM</code></span> | 100 | הדיוק הגרוע ביותר שעוד משתמשים בו. |
| <span dir="ltr"><code>gpsMinMoveM</code></span> | 10 | תזוזה מתחת לזה היא רעידה, לא נסיעה. |
| <span dir="ltr"><code>gpsStaleSec</code></span> | 20 | גיל מרבי של מיקום לפני שמתעלמים ממנו. |
| <span dir="ltr"><code>compassMaxKt</code></span> | 3 | מהירות שמתחתיה המצפן מספק את המגמה. |
| <span dir="ltr"><code>compassFallback</code></span> | פעיל | האם המצפן רשאי להחליף את כיוון ה-GPS בכלל. |
| <span dir="ltr"><code>alertNotifyTtlSec</code></span> | 15 | כמה זמן התראה חיה לפני שהיא נמשכת מעצמה (0 = עד לסגירה ידנית). |
| <span dir="ltr"><code>headingUpMinDeltaDeg</code></span> | 3 | שינוי מגמה קטן מכדי לסובב מפה במצב "מגמה למעלה". |
| <span dir="ltr"><code>crosshair*</code></span> | — | גודל, עובי, צבע, הילה ושקיפות של צלב המרכז במסכי מגע. |

## פעולות הפאנל

- **Reset all** — החזרת כל הקבועים לברירת המחדל במקור.
- **Copy JSON** — העתקת מלוא הערכים הנוכחיים ללוח, מוכנים להדבקה חזרה בברירות המחדל של הקבועים ב-<span dir="ltr"><code>docs/app/core.js</code></span>.

## שמירה

שינויי כוונון הם **מקומיים לעמוד ואינם נשמרים** — טעינה מחדש (בלי <span dir="ltr"><code>?tune=1</code></span>, או עם <span dir="ltr"><code>?tune=0</code></span>) מחזירה את האפליקציה לברירות המחדל במקור. רק מיקום חלון הפאנל נשמר. כך ניסויים אינם דולפים לסשן רגיל; כדי להפוך ערך לקבוע, השתמשו ב-**Copy JSON** ובצעו commit לקבועי המקור.

## ראו גם

- [תכונות](Features-he#תצוגה-display)
- [ארכיטקטורה](Architecture-he)
- [תרומה לפרויקט](Contributing-he)

</div>
