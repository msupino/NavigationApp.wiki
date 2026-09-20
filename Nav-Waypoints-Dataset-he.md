<div dir="rtl">

🇬🇧 [English](Nav-Waypoints-Dataset)

# מאגרי נקודות ניווט

נקודות הדיווח **נגזרות מגרף המסלולים של השכבה**. <bdi dir="ltr"><code>navDataPrefix</code></bdi> בוחר את הגרף:

- <bdi dir="ltr"><code>docs/data/cvfr-route-graph.json</code></bdi>
- <bdi dir="ltr"><code>docs/data/lsa-route-graph.json</code></bdi>
- <bdi dir="ltr"><code>docs/data/heli-route-graph.json</code></bdi>

הפונקציה <bdi dir="ltr"><code>navWaypointsFromGraph()</code></bdi> בקובץ <bdi dir="ltr"><code>docs/app/route-graph-shapes.js</code></bdi> בונה את
המבנה הישן מתוך <bdi dir="ltr"><code>nodes</code></bdi>, כך שהצרכנים עדיין מקבלים <bdi dir="ltr"><code>{waypoints: [...]}</code></bdi> ל־CVFR
ו־<bdi dir="ltr"><code>{points: [...]}</code></bdi> ל־LSA ולמסוקים. המבנה עדיין
<bdi dir="ltr"><code>{name, en, he, lat, lng, report}</code></bdi>, כאשר <bdi dir="ltr"><code>report</code></bdi> מציין דיווח חובה או לפי דרישה.

בגרף CVFR יש **195 צמתים בסך הכול**: 173 צמתים מסוג נקודת ציון ו־22 צמתי קצה מינימליים של שדות תעופה.
מבין נקודות הציון, **172** הן חברות בשכבת CVFR ו־**170** נגזרות כנקודות דיווח פעילות. שניים מוחרגים
באמצעות <bdi dir="ltr"><code>active: false</code></bdi> — <bdi dir="ltr"><code>ZRANA</code></bdi> (רעננה מרכז) ו־<bdi dir="ltr"><code>RANNO</code></bdi> (רעננה צפון) הם שמות
יישובים שבנייה מחדש מתצלום המפה זיהתה בטעות כנקודות דיווח חובה: הם נושאים עיגול
יישוב רגיל ולא משולש נקודת דיווח, ואין להם קטע מסלול לאף כיוון. הם נשמרים ולא
נמחקים, כדי שהקואורדינטות והשמות יישרדו אם מהדורה עתידית תכיר בהם.

ברירת המחדל של <bdi dir="ltr"><code>active</code></bdi> היא **אמת כשהשדה חסר**, וזאת בכוונה: שדה חסר או שגוי יכול
רק *להציג* שם יישוב, לעולם לא *להסתיר* נקודת דיווח מפורסמת.

צומת יכול לשאת גם <bdi dir="ltr"><code>hotspot</code></bdi>, שמכריח נקודה להיכלל ברשימת הצמתים או להיגרע ממנה. בלעדיו
היישום גוזר את התשובה מהגרף: צומת מסוג נקודת ציון עם **יותר משני שכנים דו-כיווניים שונים**
נחשב צומת (קטעים חד-כיווניים או חסומים אינם נספרים). ערך מפורש תמיד גובר, כולל <bdi dir="ltr"><code>false</code></bdi>.
<bdi dir="ltr"><code>?hotspots=1</code></bdi> מקיף את כל הקבוצה על המפה; ראו [כלים נסתרים](Hidden-Tools-he).

צומת יכול לשאת גם <bdi dir="ltr"><code>noSegmentsReason</code></bdi> — נקודה מפורסמת שאין לה קטע בגרף הזה כדין,
למשל נקודה על נתיב צבאי. בנתונים הן נראות זהות לשם יישוב, ולכן הנימוק נדרש: בלעדיו,
מעבר ניקיון מתבקש של "הסר צמתים שאיש אינו מנתב דרכם" היה מוחק נקודות דיווח אמיתיות.

מקור האמת של CVFR הוא טבלת נקודות הציון במפת CVFR שפרסמה רת״א (עמוד 113,
מהדורת 2025). הגרף שומר 22 צמתי שדות מינימליים כדי לשמור על חיבורי הקטעים. נתוני ARP, מסלולים,
הדפיות ותדרים מלאים נשמרים ב־<bdi dir="ltr"><code>docs/data/airfields.json</code></bdi> ואינם נכללים בהיטל נקודות הציון.

<div dir="ltr">

```bash
node -e 'const g=JSON.parse(require("fs").readFileSync("docs/data/cvfr-route-graph.json","utf8"));
const n=Object.values(g.nodes), c=n.filter(x=>x.kind==="waypoint"&&x.layers.includes("cvfr"));
console.log("total",n.length,"| CVFR members",c.length,"| active",c.filter(x=>x.active!==false).length,"| airfields",n.filter(x=>x.kind==="airfield").length)'
```

</div>

עדכון נתונים נעשה דרך Issue ו־PR מענף תכונה אל <bdi dir="ltr"><code>dev</code></bdi>, תוך שמירת המבנה, בדיקת
שינויי קוד/קואורדינטות והרצת בדיקות הנתונים. תהליך הפריסה מחליף אוטומטית את
ערכי <bdi dir="ltr"><code>data/*.json?v=</code></bdi> ב־SHA; אין להעלות גרסת URL ידנית.

</div>
