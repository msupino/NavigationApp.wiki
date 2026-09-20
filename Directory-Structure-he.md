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

סדר הסקריפטים מוגדר ב־<span dir="ltr"><code>docs/index.html</code></span>: ‏<span dir="ltr"><code>core</code></span>, ‏<span dir="ltr"><code>route-graph-shapes</code></span>, ‏<span dir="ltr"><code>terrain</code></span>,
‏<span dir="ltr"><code>draw</code></span>, ‏<span dir="ltr"><code>interact</code></span>, ‏<span dir="ltr"><code>io</code></span>, עזרי גובה, ‏<span dir="ltr"><code>gdrive</code></span>, ‏<span dir="ltr"><code>gps</code></span>, ‏<span dir="ltr"><code>ui</code></span>, ‏<span dir="ltr"><code>editor</code></span>, ‏<span dir="ltr"><code>assistant</code></span>,
ולבסוף ‏<span dir="ltr"><code>offline-tiles</code></span>. יש להריץ <span dir="ltr"><code>node --check</code></span> לכל JavaScript ששונה.

מאגרי שכבה משתמשים בקידומות <span dir="ltr"><code>cvfr-</code></span>, <span dir="ltr"><code>lsa-</code></span> או <span dir="ltr"><code>heli-</code></span>. נקודות הדיווח, גבהי
הקטעים ונקודות חילופי התדר מגיעים מקובץ אחד לכל שכבה, <span dir="ltr"><code>*-route-graph.json</code></span>, ו־
<span dir="ltr"><code>docs/app/route-graph-shapes.js</code></span> גוזר ממנו את שלושת המבנים בזמן ריצה.

ברירת המחדל האנגלית ב־<span dir="ltr"><code>docs/app/core.js</code></span>; הקובץ <span dir="ltr"><code>docs/i18n/en/strings.js</code></span> ריק
בכוונה ו־<span dir="ltr"><code>docs/i18n/he/strings.js</code></span> מכיל דריסות בעברית.

פריסה מהימנה ממפה <span dir="ltr"><code>main/docs/</code></span> לשורש ו־<span dir="ltr"><code>dev/docs/</code></span> ל־<span dir="ltr"><code>/staging/</code></span>. קוד PR קיים
רק ב־artifact של הריצה לבדיקות localhost ואינו תצוגה ציבורית להרצה.

</div>
