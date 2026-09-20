<div dir="rtl">

🇬🇧 [English](Service-Worker)

# Service worker

<span dir="ltr"><code>docs/sw.js</code></span> מנהל שני מטמונים נפרדים:

- <span dir="ltr"><code>CACHE</code></span> (<span dir="ltr"><code>navaid-&lt;build&gt;</code></span>) — קבצי האפליקציה ותלויות runtime מוצמדות.
- <span dir="ltr"><code>TILE_CACHE</code></span> (<span dir="ltr"><code>navaid-tiles-v1</code></span>) — חבילות מפה ש־<span dir="ltr"><code>offline-tiles.js</code></span> מוריד במפורש.

ב־activation נמחקים מטמוני אפליקציה ישנים, אבל <span dir="ltr"><code>TILE_CACHE</code></span> נשמר תמיד. אסור
להחליף זאת במחיקה של כל cache שאינו <span dir="ltr"><code>CACHE</code></span>, משום שהדבר ימחק חבילות מפה גדולות
שהמשתמש הוריד.

ניווט HTML הוא network-first ושומר רק תשובות מוצלחות, עם fallback לאפליקציה
במצב לא מקוון. נכסים עם גרסה הם cache-first ומסירים גרסאות ישנות של אותו נתיב.

בקשות לאריחי מפה עוברות דרך המטמון רק כאשר <span dir="ltr"><code>tilePackReady</code></span> מאשר שחבילה קיימת.
hit מוגש מהחבילה; miss עובר לרשת ואינו נשמר אוטומטית. הודעת
<span dir="ltr"><code>tile-pack-changed</code></span> מרעננת את הדגל ואת ידית המטמון לאחר הורדה או מחיקה.

הפריסה משכתבת את שם מטמון האפליקציה ואת <span dir="ltr"><code>?v=</code></span> ל־SHA, אך שם מטמון האריחים נשאר
יציב כדי לשמור את החבילות.

</div>
