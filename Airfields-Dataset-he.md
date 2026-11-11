<div dir="rtl">

🇬🇧 [English](Airfields-Dataset)

# מאגר שדות התעופה

<span dir="ltr"><code>docs/data/airfields.json</code></span> מכיל כעת **27** שדות במערך העליון <span dir="ltr"><code>airfields</code></span>.
המאגר משמש לסמנים, חיפוש והצמדה, מסלולים/גובה/תדרים/מזג אוויר, שכבות בחוצץ
ומפות PDF. הוא נפרד ממאגרי נקודות הניווט לפי שכבה.

לכל רשומה יש <span dir="ltr"><code>name</code></span>, שמות <span dir="ltr"><code>he</code></span>/<span dir="ltr"><code>en</code></span>, וקואורדינטות <span dir="ltr"><code>lat</code></span>/<span dir="ltr"><code>lng</code></span>. רשומות שנבדקו
עשויות לכלול <span dir="ltr"><code>elev_ft</code></span>, תדרים, מסלולים, שמות מפות וגבולות שכבות; רשומת מפה
בסיסית יכולה להכיל רק שמות וקואורדינטות.

מקור הנתונים וחוזה האימות מתועדים במטא־נתונים של הקובץ וב־
<span dir="ltr"><code>tests/airfields-dataset.spec.js</code></span>. לאחר שינוי קואורדינטות יש להריץ
<span dir="ltr"><code>node scripts/sync-airfield-test-arps.js</code></span> ואת בדיקות השדות/ARP.

## שעות פעילות מפורסמות

<span dir="ltr"><code>docs/data/airfield-hours.json</code></span> מכיל את **שעות הפעילות המפורסמות** של 15 השדות שדפי הפמ"ת שלהם
מפרסמים אותן, לפי קוד ICAO: נוסח הפמ"ת בעברית ובאנגלית, הכללים בצורה ש-<span dir="ltr"><code>docs/app/airfield-hours.js</code></span>
מחשב (שעות, זריחה/שקיעה/דמדומים אזרחיים, ימי השבוע, חגים וערבי חג, שעון קיץ), והמקור — כותרת דף
הפמ"ת, העדכון, התאריך וה-SHA-512. הוא נקרא ביד מסעיף 6 בדפי המלל של כל שדה, או מ-AD 2.3 בנמלים
הבינלאומיים. החלונית מציגה אותו — ראו [החלונית](Inspector-he#שדה-תעופה-שעות-פעילות).

**שמירה על עדכניות:**

- <span dir="ltr"><code>scripts/aip-drift.py</code></span> (יומי, בתהליך *AIP plate designations*) מדווח גם על דף שעות שה-hash שלו
  יצא מהאינדקס של רשות התעופה האזרחית — הדף עודכן וצריך לקרוא את השעות מחדש.
- תהליך **AIP updates** (<span dir="ltr"><code>aip-updates.yml</code></span>, יומי 04:41 UTC) משווה את כל אינדקס הפמ"ת לזה של
  היום הקודם, וכשדף נוסף, עודכן או הוסר הוא פותח issue חדש **המוקצה לבעל המאגר**, מקובץ לפי *דפי שעות
  פעילות*, *תרשימים שאנו משלחים*, *גיליונות CVFR* ו*כל השאר*. ריצה ראשונה, או אינדקס שאינו זמין,
  רושמים או שומרים את נקודת הבסיס ולא פותחים דבר.

## מפות BYOP

<span dir="ltr"><code>docs/byop/</code></span> הוא מרחב כתובות ציבורי ויציב ב־Pages. הפריסה שומרת עותק אחד בשורש
הייצור, ו־staging מפנה אליו כדי לא להכפיל את חבילת ה־PDF הגדולה. החוצץ פותח את
הקבצים שמופיעים בשדה <span dir="ltr"><code>plates</code></span>.

תהליך הפריסה משכתב אוטומטית את ערכי cache-bust של הנתונים; אין להעלות ידנית
את <span dir="ltr"><code>airfields.json?v=</code></span>.


## אורך ורוחב המסלול

<span dir="ltr"><code>runwayDims</code></span> מפרט כל מסלול כפי שמפת הפמ״ת שלו מפרסמת: <span dir="ltr"><code>rwy</code></span> (<span dir="ltr"><code>15/33</code></span>, או כיוון אחד כששני הכיוונים שונים, כמו בראש פינה), <span dir="ltr"><code>lengthM</code></span> ו‑<span dir="ltr"><code>widthM</code></span>. הם נקראו ידנית מסעיף 9 (*נתוני המסלול*) בחוברת של כל שדה, או מ‑AD 2.12 לבן גוריון, רמון וחיפה; של ערד מתרשים השדה. חלונית השדה מציגה כל מסלול ברגל ובסוגריים במטרים, אורך × רוחב, למשל *מסלול 15/33 · <span dir="ltr">4,324 ft (1,318 m) × 98 ft (30 m)</span>*. הרגל מחושבת מהמטרים ותואמת את הרגל שבמפות. לשדות בלי מפת פמ״ת (שדות צבאיים, גבולות, קדם, עין ורד) אין נתון.

## תיאום חנייה מראש

שדה שהפמ״ת דורש לתאם בו חנייה **לפני ההמראה** נושא אובייקט <span dir="ltr"><code>parking</code></span>: <span dir="ltr"><code>rule</code></span> (<span dir="ltr"><code>over1h</code></span>,
<span dir="ltr"><code>always</code></span>, <span dir="ltr"><code>heli</code></span> או <span dir="ltr"><code>landing</code></span>), ולצידו <span dir="ltr"><code>email</code></span> / <span dir="ltr"><code>opsEmail</code></span> / <span dir="ltr"><code>phone</code></span> המפורסמים, ככל שקיימים.
כפתור **בקשת חנייה** בתוכנית הטיסה קורא אותו — ראו
[הגשת תוכנית טיסה](Submit-Flight-Plan-he). בשדות שאינם דורשים דבר אין מפתח <span dir="ltr"><code>parking</code></span> כלל.

</div>
