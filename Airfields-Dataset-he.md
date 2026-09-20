<div dir="rtl">

🇬🇧 [English](Airfields-Dataset)

# מאגר שדות התעופה

<bdi dir="ltr"><code>docs/data/airfields.json</code></bdi> מכיל כעת **27** שדות במערך העליון <bdi dir="ltr"><code>airfields</code></bdi>.
המאגר משמש לסמנים, חיפוש והצמדה, מסלולים/גובה/תדרים/מזג אוויר, שכבות בחוצץ
ומפות PDF. הוא נפרד ממאגרי נקודות הניווט לפי שכבה.

לכל רשומה יש <bdi dir="ltr"><code>name</code></bdi>, שמות <bdi dir="ltr"><code>he</code></bdi>/<bdi dir="ltr"><code>en</code></bdi>, וקואורדינטות <bdi dir="ltr"><code>lat</code></bdi>/<bdi dir="ltr"><code>lng</code></bdi>. רשומות שנבדקו
עשויות לכלול <bdi dir="ltr"><code>elev_ft</code></bdi>, תדרים, מסלולים, שמות מפות וגבולות שכבות; רשומת מפה
בסיסית יכולה להכיל רק שמות וקואורדינטות.

מקור הנתונים וחוזה האימות מתועדים במטא־נתונים של הקובץ וב־
<bdi dir="ltr"><code>tests/airfields-dataset.spec.js</code></bdi>. לאחר שינוי קואורדינטות יש להריץ
<bdi dir="ltr"><code>node scripts/sync-airfield-test-arps.js</code></bdi> ואת בדיקות השדות/ARP.

## מפות BYOP

<bdi dir="ltr"><code>docs/byop/</code></bdi> הוא מרחב כתובות ציבורי ויציב ב־Pages. הפריסה שומרת עותק אחד בשורש
הייצור, ו־staging מפנה אליו כדי לא להכפיל את חבילת ה־PDF הגדולה. החוצץ פותח את
הקבצים שמופיעים בשדה <bdi dir="ltr"><code>plates</code></bdi>.

תהליך הפריסה משכתב אוטומטית את ערכי cache-bust של הנתונים; אין להעלות ידנית
את <bdi dir="ltr"><code>airfields.json?v=</code></bdi>.


## תיאום חנייה מראש

שדה שהפמ״ת דורש לתאם בו חנייה **לפני ההמראה** נושא אובייקט <bdi dir="ltr"><code>parking</code></bdi>: <bdi dir="ltr"><code>rule</code></bdi> (<bdi dir="ltr"><code>over1h</code></bdi>,
<bdi dir="ltr"><code>always</code></bdi>, <bdi dir="ltr"><code>heli</code></bdi> או <bdi dir="ltr"><code>landing</code></bdi>), ולצידו <bdi dir="ltr"><code>email</code></bdi> / <bdi dir="ltr"><code>opsEmail</code></bdi> / <bdi dir="ltr"><code>phone</code></bdi> המפורסמים, ככל שקיימים.
כפתור **בקשת חנייה** בתוכנית הטיסה קורא אותו — ראו
[הגשת תוכנית טיסה](Submit-Flight-Plan-he). בשדות שאינם דורשים דבר אין מפתח <bdi dir="ltr"><code>parking</code></bdi> כלל.

</div>
