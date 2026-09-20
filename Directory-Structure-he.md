<div dir="rtl">

🇬🇧 [English](Directory-Structure)

# מבנה התיקיות

NavAid הוא אתר סטטי ללא build step.

<div dir="ltr">

```text
docs/
├── index.html, sw.js, manifest.json, robots.txt, sitemap.xml
├── app/       # JavaScript גלובלי מסודר ו-style.css
├── data/      # מאגרי JSON בזמן ריצה
├── i18n/      # overlay אנגלי ריק ודריסות בעברית
├── assets/    # סמלים ותמונות
├── byop/      # כתובות PDF ציבוריות ויציבות
└── legacy/    # מחולל מפה היסטורי שאינו בשימוש
mobile/shell/  # stub קטן; אפליקציית Capacitor פותחת את האתר החי
tests/         # בדיקות Playwright ובדיקות סטטיות
```

</div>

סדר הסקריפטים מוגדר ב־<bdi dir="ltr"><code>docs/index.html</code></bdi>: ‏<bdi dir="ltr"><code>core</code></bdi>, ‏<bdi dir="ltr"><code>route-graph-shapes</code></bdi>, ‏<bdi dir="ltr"><code>terrain</code></bdi>,
‏<bdi dir="ltr"><code>draw</code></bdi>, ‏<bdi dir="ltr"><code>interact</code></bdi>, ‏<bdi dir="ltr"><code>io</code></bdi>, עזרי גובה, ‏<bdi dir="ltr"><code>gdrive</code></bdi>, ‏<bdi dir="ltr"><code>gps</code></bdi>, ‏<bdi dir="ltr"><code>ui</code></bdi>, ‏<bdi dir="ltr"><code>editor</code></bdi>, ‏<bdi dir="ltr"><code>assistant</code></bdi>,
ולבסוף ‏<bdi dir="ltr"><code>offline-tiles</code></bdi>. יש להריץ <bdi dir="ltr"><code>node --check</code></bdi> לכל JavaScript ששונה.

מאגרי שכבה משתמשים בקידומות <bdi dir="ltr"><code>cvfr-</code></bdi>, <bdi dir="ltr"><code>lsa-</code></bdi> או <bdi dir="ltr"><code>heli-</code></bdi>. נקודות הדיווח, גבהי
הקטעים ונקודות חילופי התדר מגיעים מקובץ אחד לכל שכבה, <bdi dir="ltr"><code>*-route-graph.json</code></bdi>, ו־
<bdi dir="ltr"><code>docs/app/route-graph-shapes.js</code></bdi> גוזר ממנו את שלושת המבנים בזמן ריצה.

ברירת המחדל האנגלית ב־<bdi dir="ltr"><code>docs/app/core.js</code></bdi>; הקובץ <bdi dir="ltr"><code>docs/i18n/en/strings.js</code></bdi> ריק
בכוונה ו־<bdi dir="ltr"><code>docs/i18n/he/strings.js</code></bdi> מכיל דריסות בעברית.

פריסה מהימנה ממפה <bdi dir="ltr"><code>main/docs/</code></bdi> לשורש ו־<bdi dir="ltr"><code>dev/docs/</code></bdi> ל־<bdi dir="ltr"><code>/staging/</code></bdi>. קוד PR קיים
רק ב־artifact של הריצה לבדיקות localhost ואינו תצוגה ציבורית להרצה.

</div>
