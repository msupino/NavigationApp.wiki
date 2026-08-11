<div dir="rtl">

🇬🇧 [English](Nav-Waypoints-Dataset)

# מאגרי נקודות ניווט

נקודות הדיווח **נגזרות מגרף המסלולים של השכבה** — קובצי
`*-nav-waypoints.json` הנפרדים אינם קיימים עוד. `navDataPrefix` בוחר את הגרף:

- `docs/data/cvfr-route-graph.json`
- `docs/data/lsa-route-graph.json`
- `docs/data/heli-route-graph.json`

הפונקציה `navWaypointsFromGraph()` בקובץ `docs/app/route-graph-shapes.js` בונה את
המבנה הישן מתוך `nodes`, כך שהצרכנים עדיין מקבלים `{waypoints: [...]}` ל־CVFR
ו־`{points: [...]}` ל־LSA ולמסוקים. המבנה עדיין
`{name, en, he, lat, lng, report}`, כאשר `report` מציין דיווח חובה או לפי דרישה.

בגרף CVFR יש **172** צמתים, ומתוכם **170** נגזרים כנקודות דיווח. שניים מוחרגים
באמצעות `active: false` — `ZRANA` (רעננה מרכז) ו־`RANNO` (רעננה צפון) הם שמות
יישובים שבנייה מחדש מתצלום המפה זיהתה בטעות כנקודות דיווח חובה: הם נושאים עיגול
יישוב רגיל ולא משולש נקודת דיווח, ואין להם קטע מסלול לאף כיוון. הם נשמרים ולא
נמחקים, כדי שהקואורדינטות והשמות יישרדו אם מהדורה עתידית תכיר בהם.

ברירת המחדל של `active` היא **אמת כשהשדה חסר**, וזאת בכוונה: שדה חסר או שגוי יכול
רק *להציג* שם יישוב, לעולם לא *להסתיר* נקודת דיווח מפורסמת.

צומת יכול לשאת גם `noSegmentsReason` — נקודה מפורסמת שאין לה קטע בגרף הזה כדין,
למשל נקודה על נתיב צבאי. בנתונים הן נראות זהות לשם יישוב, ולכן הנימוק נדרש: בלעדיו,
מעבר ניקיון מתבקש של "הסר צמתים שאיש אינו מנתב דרכם" היה מוחק נקודות דיווח אמיתיות.

מקור האמת של CVFR הוא טבלת נקודות הציון במפת CVFR שפרסמה רת״א (עמוד 113,
מהדורת 2025). נקודות ARP של שדות נשמרות בנפרד ב־`docs/data/airfields.json`.

```bash
node -e 'const g=JSON.parse(require("fs").readFileSync("docs/data/cvfr-route-graph.json","utf8"));
const n=Object.values(g.nodes).filter(x=>x.layers.includes("cvfr"));
console.log("nodes", n.length, "| active", n.filter(x=>x.active!==false).length)'
```

עדכון נתונים נעשה דרך Issue ו־PR מענף תכונה אל `dev`, תוך שמירת המבנה, בדיקת
שינויי קוד/קואורדינטות והרצת בדיקות הנתונים. תהליך הפריסה מחליף אוטומטית את
ערכי `data/*.json?v=` ב־SHA; אין להעלות גרסת URL ידנית.

</div>
