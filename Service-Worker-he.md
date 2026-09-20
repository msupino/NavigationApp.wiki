<div dir="rtl">

🇬🇧 [English](Service-Worker)

# Service worker

<bdi dir="ltr"><code>docs/sw.js</code></bdi> מנהל שני מטמונים נפרדים:

- <bdi dir="ltr"><code>CACHE</code></bdi> (<bdi dir="ltr"><code>navaid-&lt;build&gt;</code></bdi>) — קבצי האפליקציה ותלויות runtime מוצמדות.
- <bdi dir="ltr"><code>TILE_CACHE</code></bdi> (<bdi dir="ltr"><code>navaid-tiles-v1</code></bdi>) — חבילות מפה ש־<bdi dir="ltr"><code>offline-tiles.js</code></bdi> מוריד במפורש.

ב־activation נמחקים מטמוני אפליקציה ישנים, אבל <bdi dir="ltr"><code>TILE_CACHE</code></bdi> נשמר תמיד. אסור
להחליף זאת במחיקה של כל cache שאינו <bdi dir="ltr"><code>CACHE</code></bdi>, משום שהדבר ימחק חבילות מפה גדולות
שהמשתמש הוריד.

ניווט HTML הוא network-first ושומר רק תשובות מוצלחות, עם fallback לאפליקציה
במצב לא מקוון. נכסים עם גרסה הם cache-first ומסירים גרסאות ישנות של אותו נתיב.

בקשות לאריחי מפה עוברות דרך המטמון רק כאשר <bdi dir="ltr"><code>tilePackReady</code></bdi> מאשר שחבילה קיימת.
hit מוגש מהחבילה; miss עובר לרשת ואינו נשמר אוטומטית. הודעת
<bdi dir="ltr"><code>tile-pack-changed</code></bdi> מרעננת את הדגל ואת ידית המטמון לאחר הורדה או מחיקה.

הפריסה משכתבת את שם מטמון האפליקציה ואת <bdi dir="ltr"><code>?v=</code></bdi> ל־SHA, אך שם מטמון האריחים נשאר
יציב כדי לשמור את החבילות.

</div>
