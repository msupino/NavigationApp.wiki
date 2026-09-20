<div dir="rtl">

🇬🇧 [English](Nav-Waypoints-Dataset)

# מאגרי נקודות ניווט

נקודות הדיווח **נגזרות מגרף המסלולים של השכבה**. <span dir="ltr"><code>navDataPrefix</code></span> בוחר את הגרף:

- <span dir="ltr"><code>docs/data/cvfr-route-graph.json</code></span>
- <span dir="ltr"><code>docs/data/lsa-route-graph.json</code></span>
- <span dir="ltr"><code>docs/data/heli-route-graph.json</code></span>

הפונקציה <span dir="ltr"><code>navWaypointsFromGraph()</code></span> בקובץ <span dir="ltr"><code>docs/app/route-graph-shapes.js</code></span> בונה את
המבנה הישן מתוך <span dir="ltr"><code>nodes</code></span>, כך שהצרכנים עדיין מקבלים <span dir="ltr"><code>{waypoints: [...]}</code></span> ל־CVFR
ו־<span dir="ltr"><code>{points: [...]}</code></span> ל־LSA ולמסוקים. המבנה עדיין
<span dir="ltr"><code>{name, en, he, lat, lng, report}</code></span>, כאשר <span dir="ltr"><code>report</code></span> מציין דיווח חובה או לפי דרישה.

בגרף CVFR יש **195 צמתים בסך הכול**: 173 צמתים מסוג נקודת ציון ו־22 צמתי קצה מינימליים של שדות תעופה.
מבין נקודות הציון, **172** הן חברות בשכבת CVFR ו־**170** נגזרות כנקודות דיווח פעילות. שניים מוחרגים
באמצעות <span dir="ltr"><code>active: false</code></span> — <span dir="ltr"><code>ZRANA</code></span> (רעננה מרכז) ו־<span dir="ltr"><code>RANNO</code></span> (רעננה צפון) הם שמות
יישובים שבנייה מחדש מתצלום המפה זיהתה בטעות כנקודות דיווח חובה: הם נושאים עיגול
יישוב רגיל ולא משולש נקודת דיווח, ואין להם קטע מסלול לאף כיוון. הם נשמרים ולא
נמחקים, כדי שהקואורדינטות והשמות יישרדו אם מהדורה עתידית תכיר בהם.

ברירת המחדל של <span dir="ltr"><code>active</code></span> היא **אמת כשהשדה חסר**, וזאת בכוונה: שדה חסר או שגוי יכול
רק *להציג* שם יישוב, לעולם לא *להסתיר* נקודת דיווח מפורסמת.

צומת יכול לשאת גם <span dir="ltr"><code>hotspot</code></span>, שמכריח נקודה להיכלל ברשימת הצמתים או להיגרע ממנה. בלעדיו
היישום גוזר את התשובה מהגרף: צומת מסוג נקודת ציון עם **יותר משני שכנים דו-כיווניים שונים**
נחשב צומת (קטעים חד-כיווניים או חסומים אינם נספרים). ערך מפורש תמיד גובר, כולל <span dir="ltr"><code>false</code></span>.
<span dir="ltr"><code>?hotspots=1</code></span> מקיף את כל הקבוצה על המפה; ראו [כלים נסתרים](Hidden-Tools-he).

צומת יכול לשאת גם <span dir="ltr"><code>noSegmentsReason</code></span> — נקודה מפורסמת שאין לה קטע בגרף הזה כדין,
למשל נקודה על נתיב צבאי. בנתונים הן נראות זהות לשם יישוב, ולכן הנימוק נדרש: בלעדיו,
מעבר ניקיון מתבקש של "הסר צמתים שאיש אינו מנתב דרכם" היה מוחק נקודות דיווח אמיתיות.

מקור האמת של CVFR הוא טבלת נקודות הציון במפת CVFR שפרסמה רת״א (עמוד 113,
מהדורת 2025). הגרף שומר 22 צמתי שדות מינימליים כדי לשמור על חיבורי הקטעים. נתוני ARP, מסלולים,
הדפיות ותדרים מלאים נשמרים ב־<span dir="ltr"><code>docs/data/airfields.json</code></span> ואינם נכללים בהיטל נקודות הציון.

<div dir="ltr">

```bash
node -e 'const g=JSON.parse(require("fs").readFileSync("docs/data/cvfr-route-graph.json","utf8"));
const n=Object.values(g.nodes), c=n.filter(x=>x.kind==="waypoint"&&x.layers.includes("cvfr"));
console.log("total",n.length,"| CVFR members",c.length,"| active",c.filter(x=>x.active!==false).length,"| airfields",n.filter(x=>x.kind==="airfield").length)'
```

</div>

עדכון נתונים נעשה דרך Issue ו־PR מענף תכונה אל <span dir="ltr"><code>dev</code></span>, תוך שמירת המבנה, בדיקת
שינויי קוד/קואורדינטות והרצת בדיקות הנתונים. תהליך הפריסה מחליף אוטומטית את
ערכי <span dir="ltr"><code>data/*.json?v=</code></span> ב־SHA; אין להעלות גרסת URL ידנית.

</div>
