<div dir="rtl">

🇬🇧 [English](Nav-Waypoints-Dataset)

# מאגרי נקודות ניווט

NavAid טוען מאגר לפי שכבת המפה הפעילה (`navDataPrefix`):

- `docs/data/cvfr-nav-waypoints.json`
- `docs/data/lsa-nav-waypoints.json`
- `docs/data/heli-nav-waypoints.json`

במאגר CVFR יש כעת **172** נקודות במערך `waypoints`. המבנה הוא
`{name, en, he, lat, lng, report}`, כאשר `report` מציין דיווח חובה או לפי דרישה.
למאגרי LSA והמסוקים יש מערך `points` במבנה הנוכחי שלהם.

מקור האמת של CVFR הוא טבלת נקודות הציון במפת CVFR שפרסמה רת״א (עמוד 113,
מהדורת 2025). נקודות ARP של שדות נשמרות בנפרד ב־`docs/data/airfields.json`.

```bash
node -e 'console.log(JSON.parse(require("fs").readFileSync("docs/data/cvfr-nav-waypoints.json","utf8")).waypoints.length)'
```

עדכון נתונים נעשה דרך Issue ו־PR מענף תכונה אל `dev`, תוך שמירת המבנה, בדיקת
שינויי קוד/קואורדינטות והרצת בדיקות הנתונים. תהליך הפריסה מחליף אוטומטית את
ערכי `data/*.json?v=` ב־SHA; אין להעלות גרסת URL ידנית.

</div>
