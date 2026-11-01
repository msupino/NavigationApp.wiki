<div dir="rtl">

🇬🇧 [English](Architecture)

# ארכיטקטורה

NavAid הוא HTML / CSS / JavaScript פשוט מעל Leaflet. **ללא שלב בנייה (build)**, ללא bundler, ללא transpiler. מה שמופץ ב-<span dir="ltr"><code>docs/</code></span> הוא בדיוק מה שרץ.

## מבנה הקבצים

ראו [Directory Structure](Directory-Structure-he) לעץ <span dir="ltr"><code>docs/</code></span> הנוכחי. בקצרה: קוד זמן-ריצה יושב ב-<span dir="ltr"><code>docs/app/</code></span>, מאגרי נתונים ב-<span dir="ltr"><code>docs/data/</code></span>, חבילות שפה ב-<span dir="ltr"><code>docs/i18n/</code></span>, תמונות דפדפן ב-<span dir="ltr"><code>docs/assets/</code></span>, וקובצי מפה סטטית ישנים ב-<span dir="ltr"><code>docs/legacy/</code></span>.

## סדר טעינת המודולים

תגי <span dir="ltr"><code>&lt;script&gt;</code></span> ב-<span dir="ltr"><code>index.html</code></span> נטענים בסדר המדויק הזה — אין <span dir="ltr"><code>import</code></span>ים:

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

כל מודול מצרף את הממשק הציבורי שלו ל-<span dir="ltr"><code>window.NavAid</code></span> או נשען על פונקציה גלובלית ממודול קודם. אין מערכת מודולים.

הטעינה מתבצעת **בשני שלבים**. הראשון, שמסתיים ב-<span dir="ltr"><code>app/world-offline.js</code></span>, בהצהרה ובפריסת הטלפון (<span dir="ltr"><code>app/deck.js</code></span>), כולל את כל מה שהמפה הראשונה צריכה. השני (תנועה חיה, Follow me, העוזר, יומן הניווט, תוספות תא הטייס, הסיור, ו-<span dir="ltr"><code>app/ota.js</code></span> אחרון) נוסף אחרי שאריחי המפה הנראים נטענו, או אחרי 4 שניות (<span dir="ltr"><code>LATER_MAX_MS</code></span>), המוקדם מביניהם. הוא עדיין בסדר קבוע ועדיין לפני אירוע הטעינה של הדף, ולכן אסור לקוד בשלב הראשון לקרוא לשלב השני בזמן האתחול.

## מצב (State)

מרחב שמות גלובלי יחיד <span dir="ltr"><code>window.NavAid</code></span> בתוספת מספר משתנים מקומיים למודול. צורת המצב המרכזית:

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

מספר ה-<span dir="ltr"><code>legs</code></span> תמיד <span dir="ltr"><code>max(0, waypoints.length - 1)</code></span>.

## צינור הציור (Draw pipeline)

הרינדור מתבצע על <span dir="ltr"><code>&lt;canvas id="overlay"&gt;</code></span> הממוקם מעל מפת Leaflet. Leaflet מטפל באריחים + זום/הסחה; NavAid מצייר את כל השאר.

כל קריאת <span dir="ltr"><code>draw()</code></span>:

1. שינוי גודל הקנבס להתאמה לגודל המפה.
2. ניקוי.
3. הקרנת כל המיקומים דרך <span dir="ltr"><code>map.latLngToContainerPoint(...)</code></span> לקואורדינטות פיקסל נוכחיות.
4. ציור **רכיבי המסלול המרכזיים בסדר מפושט זה** (מאחור לפנים):
   - נקודות ניווט (אם המתג פעיל).
   - שדות תעופה (אם המתג פעיל).
   - רגליים (קו, חץ, תווית מרחק אמצע-רגל, חץ חזרה אם פעיל, הילה אם highlight-diff).
   - נקודות ציון (עיגול + שם / מספר).
   - הערות (רקע, ואז טקסט).
   - מסגרת עמוד (מלבן מקווקו אם A3/A4 פעיל).
5. שמירת המצב אם לא מייצאים.

הרשימה מקוצרת בכוונה. <span dir="ltr"><code>draw()</code></span> ב־<span dir="ltr"><code>docs/app/draw.js</code></span> הוא המקור המוסמך לסדר
המלא, לרבות שטח, אזורים, טבעות, שכבות VOR/NOTAM, עפיפונים, עקבות, מיקום עצמי,
מידע וכרטיס תוכנית הטיסה.

<span dir="ltr"><code>draw()</code></span> עטוף ב-<span dir="ltr"><code>scheduleDraw()</code></span> שמכווץ קריאות מרובות ל-<span dir="ltr"><code>requestAnimationFrame</code></span> יחיד, ומונע צייר-יתר בזמן הסחה/זום/סיבוב.

## בדיקת פגיעה (Hit testing)

<span dir="ltr"><code>interact.js</code></span> משקף בדרך כלל את עדיפות הציור **בסדר הפוך** כך שהרכיב העליון
מנצח. קואורדינטות הלחיצה מומרות לפיקסלים במכל המפה; לכל סוג רכיב יש פונקציית
<span dir="ltr"><code>hit*</code></span>. הסדר המפושט של רכיבי המסלול המרכזיים הוא:

<div dir="ltr">

```
hitNote -> hitWaypoint -> hitLegLabel -> hitLeg -> hitPageFrame
```

</div>

זה תואם את סדר הציור כך שהערות חופפות נשארות ניתנות לבחירה מעל נקודות ציון.
<span dir="ltr"><code>interact.js</code></span> הוא המקור המוסמך גם לעדיפויות הנוספות של תוויות קשר, סמני שכבה,
NOTAM/בועות, עפיפוני מרחק מצטבר ופריטים נבחרים.

## סיבוב המפה

דרך תוסף <span dir="ltr"><code>leaflet-rotate</code></span>. החוגה היא פקד DOM מותאם ליד כפתורי הזום של Leaflet. אירוע ה-<span dir="ltr"><code>rotate</code></span> מפעיל <span dir="ltr"><code>refreshDial()</code></span> + <span dir="ltr"><code>scheduleDraw()</code></span> ושומר את <span dir="ltr"><code>map.getBearing()</code></span> ל-<span dir="ltr"><code>localStorage</code></span> (מושתק בזמן ייצוא).

## צינור ייצוא PNG

ממומש ב-<span dir="ltr"><code>io.js</code></span>:

1. צילום גאומטריית מסגרת-העמוד הנוכחית.
2. בחירת זום אריח היעד: הזום המקורי הגבוה ביותר שמשאיר את תיבת התוחם המסובבת ≤ 10,000 × 10,000 פיקסל.
3. בניית רשת אריחים המכסה את המסגרת המסובבת.
4. גזירת בקשות אריחי flight-maps.com לגבולות המפה המפורסמים ומשיכת כל אריח (ישירות ל-OSM / Esri; דרך מראת הייצוא <span dir="ltr"><code>navaid-tiles.supino.org</code></span> עבור שכבות המפה). אריחי 404 הם ריקים צפויים ומדולגים.
5. הרכבת האריחים על קנבס מחוץ-למסך, תוך כיבוד מחוון Map opacity.
6. הקרנה + ציור השכבה מעל, כולל נקודות ניווט ושדות תעופה כשהם מופעלים.
7. המרה ל-Blob, שחרור אינטראקציית המפה, והפעלת ההורדה.

## Service worker

ראו [Service Worker](Service-Worker-he).

## בינאום (i18n)

ראו [Bilingual UI](Bilingual-UI-he). ברמת ה-DOM: תכונות <span dir="ltr"><code>data-i18n="key"</code></span> / <span dir="ltr"><code>data-i18n-title="key"</code></span> / <span dir="ltr"><code>data-i18n-placeholder="key"</code></span> נקראות מ-<span dir="ltr"><code>window.S</code></span>. אין MessageFormat / ICU; רק חיפושי מחרוזות.

## בנייה / פריסה

ללא בנייה. תיקיית <span dir="ltr"><code>docs/</code></span> היא התוצר. תהליך עבודה של GitHub Actions מרכיב <span dir="ltr"><code>main/docs/</code></span> ‎-> <span dir="ltr"><code>/</code></span> ו-<span dir="ltr"><code>dev/docs/</code></span> ‎-> <span dir="ltr"><code>/staging/</code></span>, משכתב את <span dir="ltr"><code>?v=</code></span> ואת <span dir="ltr"><code>NavAid.version</code></span> ל-short SHA של הענף, ומפרסם ל-GitHub Pages. ראו [Deployment](Deployment-he).

</div>
