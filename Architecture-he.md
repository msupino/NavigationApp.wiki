<div dir="rtl">

🇬🇧 [English](Architecture)

# ארכיטקטורה

NavAid הוא HTML / CSS / JavaScript פשוט מעל Leaflet. **ללא שלב בנייה (build)**, ללא bundler, ללא transpiler. מה שמופץ ב-<bdi dir="ltr"><code>docs/</code></bdi> הוא בדיוק מה שרץ.

## מבנה הקבצים

ראו [Directory Structure](Directory-Structure-he) לעץ <bdi dir="ltr"><code>docs/</code></bdi> הנוכחי. בקצרה: קוד זמן-ריצה יושב ב-<bdi dir="ltr"><code>docs/app/</code></bdi>, מאגרי נתונים ב-<bdi dir="ltr"><code>docs/data/</code></bdi>, חבילות שפה ב-<bdi dir="ltr"><code>docs/i18n/</code></bdi>, תמונות דפדפן ב-<bdi dir="ltr"><code>docs/assets/</code></bdi>, וקובצי מפה סטטית ישנים ב-<bdi dir="ltr"><code>docs/legacy/</code></bdi>.

## סדר טעינת המודולים

תגי <bdi dir="ltr"><code>&lt;script&gt;</code></bdi> ב-<bdi dir="ltr"><code>index.html</code></bdi> נטענים בסדר המדויק הזה — אין <bdi dir="ltr"><code>import</code></bdi>ים:

<div dir="ltr">

```text
i18n/<lang>/strings.js
  └── מגדיר window.S = { … } ל-i18n
app/core.js
  └── מרחב השמות window.NavAid, map = L.map(...), רישום הכוונון, פונקציות עזר
app/route-graph-shapes.js
  └── גוזר נקודות ניווט / גבהי קטעים / נקודות חילופי תדר מגרף השכבה
app/terrain.js
  └── רשת שטח + עזרי גובה בטוח מינימלי (MSA)
app/draw.js
  └── draw(), scheduleDraw() (מאוחד דרך rAF)
app/interact.js
  └── מטפלי אירועים של שכבת הקנבס, hit-test, גרירה
app/io.js
  └── שמירה/טעינה, exportPNG, תוכנית טיסה, KML
app/alt-pair-directions.js
  └── עזרי כיוון לזוגות גובה
app/gdrive.js
  └── ספריית מסלולים אופציונלית ב-Google Drive
app/gps.js
  └── מיקום חי, הקלטת מסלול, התראות טיסה, נפילה למצפן
app/ui.js
  └── חיווט סרגל הכלים, בורר השכבות, חוגת הסיבוב, כפתורי המפה, אתחול
app/editor.js
  └── עורך נתוני המפה של ‎?editor=1
app/assistant.js
  └── חלונית העוזר החכם (כבויה אלא אם featureAssistant דלוק)
app/offline-tiles.js
  └── חבילות מפה להורדה לשימוש לא־מקוון
```

</div>

כל מודול מצרף את הממשק הציבורי שלו ל-<bdi dir="ltr"><code>window.NavAid</code></bdi> או נשען על פונקציה גלובלית ממודול קודם. אין מערכת מודולים.

## מצב (State)

מרחב שמות גלובלי יחיד <bdi dir="ltr"><code>window.NavAid</code></bdi> בתוספת מספר משתנים מקומיים למודול. צורת המצב המרכזית:

<div dir="ltr">

```js
{
  waypoints: [{ lat, lng, name }],
  legs:      [{ inboundAltitude, outboundAltitude, flightSpeed,
                inLabel: { a, p }, outLabel: { a, p } }],
  notes:     [{ lat, lng, text, color, shape }]
}
```

</div>

מספר ה-<bdi dir="ltr"><code>legs</code></bdi> תמיד <bdi dir="ltr"><code>max(0, waypoints.length - 1)</code></bdi>.

## צינור הציור (Draw pipeline)

הרינדור מתבצע על <bdi dir="ltr"><code>&lt;canvas id="overlay"&gt;</code></bdi> הממוקם מעל מפת Leaflet. Leaflet מטפל באריחים + זום/הסחה; NavAid מצייר את כל השאר.

כל קריאת <bdi dir="ltr"><code>draw()</code></bdi>:

1. שינוי גודל הקנבס להתאמה לגודל המפה.
2. ניקוי.
3. הקרנת כל המיקומים דרך <bdi dir="ltr"><code>map.latLngToContainerPoint(...)</code></bdi> לקואורדינטות פיקסל נוכחיות.
4. ציור **רכיבי המסלול המרכזיים בסדר מפושט זה** (מאחור לפנים):
   - נקודות ניווט (אם המתג פעיל).
   - שדות תעופה (אם המתג פעיל).
   - רגליים (קו, חץ, תווית מרחק אמצע-רגל, חץ חזרה אם פעיל, הילה אם highlight-diff).
   - נקודות ציון (עיגול + שם / מספר).
   - הערות (רקע, ואז טקסט).
   - מסגרת עמוד (מלבן מקווקו אם A3/A4 פעיל).
5. שמירת המצב אם לא מייצאים.

הרשימה מקוצרת בכוונה. <bdi dir="ltr"><code>draw()</code></bdi> ב־<bdi dir="ltr"><code>docs/app/draw.js</code></bdi> הוא המקור המוסמך לסדר
המלא, לרבות שטח, אזורים, טבעות, שכבות VOR/NOTAM, עפיפונים, עקבות, מיקום עצמי,
מידע וכרטיס תוכנית הטיסה.

<bdi dir="ltr"><code>draw()</code></bdi> עטוף ב-<bdi dir="ltr"><code>scheduleDraw()</code></bdi> שמכווץ קריאות מרובות ל-<bdi dir="ltr"><code>requestAnimationFrame</code></bdi> יחיד, ומונע צייר-יתר בזמן הסחה/זום/סיבוב.

## בדיקת פגיעה (Hit testing)

<bdi dir="ltr"><code>interact.js</code></bdi> משקף בדרך כלל את עדיפות הציור **בסדר הפוך** כך שהרכיב העליון
מנצח. קואורדינטות הלחיצה מומרות לפיקסלים במכל המפה; לכל סוג רכיב יש פונקציית
<bdi dir="ltr"><code>hit*</code></bdi>. הסדר המפושט של רכיבי המסלול המרכזיים הוא:

<div dir="ltr">

```
hitNote -> hitWaypoint -> hitLegLabel -> hitLeg -> hitPageFrame
```

</div>

זה תואם את סדר הציור כך שהערות חופפות נשארות ניתנות לבחירה מעל נקודות ציון.
<bdi dir="ltr"><code>interact.js</code></bdi> הוא המקור המוסמך גם לעדיפויות הנוספות של תוויות קשר, סמני שכבה,
NOTAM/בועות, עפיפוני מרחק מצטבר ופריטים נבחרים.

## סיבוב המפה

דרך תוסף <bdi dir="ltr"><code>leaflet-rotate</code></bdi>. החוגה היא פקד DOM מותאם ליד כפתורי הזום של Leaflet. אירוע ה-<bdi dir="ltr"><code>rotate</code></bdi> מפעיל <bdi dir="ltr"><code>refreshDial()</code></bdi> + <bdi dir="ltr"><code>scheduleDraw()</code></bdi> ושומר את <bdi dir="ltr"><code>map.getBearing()</code></bdi> ל-<bdi dir="ltr"><code>localStorage</code></bdi> (מושתק בזמן ייצוא).

## צינור ייצוא PNG

ממומש ב-<bdi dir="ltr"><code>io.js</code></bdi>:

1. צילום גאומטריית מסגרת-העמוד הנוכחית.
2. בחירת זום אריח היעד: הזום המקורי הגבוה ביותר שמשאיר את תיבת התוחם המסובבת ≤ 10,000 × 10,000 פיקסל.
3. בניית רשת אריחים המכסה את המסגרת המסובבת.
4. גזירת בקשות אריחי flight-maps.com לגבולות המפה המפורסמים ומשיכת כל אריח (ישירות ל-OSM / Esri; דרך מראת הייצוא <bdi dir="ltr"><code>navaid-tiles.supino.org</code></bdi> עבור שכבות המפה). אריחי 404 הם ריקים צפויים ומדולגים.
5. הרכבת האריחים על קנבס מחוץ-למסך, תוך כיבוד מחוון Map opacity.
6. הקרנה + ציור השכבה מעל, כולל נקודות ניווט ושדות תעופה כשהם מופעלים.
7. המרה ל-Blob, שחרור אינטראקציית המפה, והפעלת ההורדה.

## Service worker

ראו [Service Worker](Service-Worker-he).

## בינאום (i18n)

ראו [Bilingual UI](Bilingual-UI-he). ברמת ה-DOM: תכונות <bdi dir="ltr"><code>data-i18n="key"</code></bdi> / <bdi dir="ltr"><code>data-i18n-title="key"</code></bdi> / <bdi dir="ltr"><code>data-i18n-placeholder="key"</code></bdi> נקראות מ-<bdi dir="ltr"><code>window.S</code></bdi>. אין MessageFormat / ICU; רק חיפושי מחרוזות.

## בנייה / פריסה

ללא בנייה. תיקיית <bdi dir="ltr"><code>docs/</code></bdi> היא התוצר. תהליך עבודה של GitHub Actions מרכיב <bdi dir="ltr"><code>main/docs/</code></bdi> ‎-> <bdi dir="ltr"><code>/</code></bdi> ו-<bdi dir="ltr"><code>dev/docs/</code></bdi> ‎-> <bdi dir="ltr"><code>/staging/</code></bdi>, משכתב את <bdi dir="ltr"><code>?v=</code></bdi> ואת <bdi dir="ltr"><code>NavAid.version</code></bdi> ל-short SHA של הענף, ומפרסם ל-GitHub Pages. ראו [Deployment](Deployment-he).

</div>
