<div dir="rtl">

🇬🇧 [English](Deployment)

# פריסה

NavAid הוא אתר סטטי שמורכב באמצעות <span dir="ltr"><code>.github/workflows/deploy.yml</code></span>. אותה בנייה מתפרסמת בשני
מארחים: הייצור ב־**Cloudflare Pages**, וה־staging והתצוגות המקדימות של Pull Requests ב־**GitHub Pages**.

| יעד | מארח | כתובת |
| --- | --- | --- |
| ייצור (<span dir="ltr"><code>main</code></span>) | Cloudflare Pages | https://navaid.supino.org/ |
| staging (<span dir="ltr"><code>dev</code></span>) | GitHub Pages | https://navaid-pr.supino.org/staging/ |
| תצוגה מקדימה של PR | GitHub Pages | https://navaid-pr.supino.org/pr/NNN/ |

- <span dir="ltr"><code>navaid.supino.org</code></span> הוא CNAME לפרויקט ב־Cloudflare Pages. המשימה <span dir="ltr"><code>deploy-cloudflare</code></span> רצה
  ל־<span dir="ltr"><code>main</code></span> בלבד (התוכנית החינמית מתירה 500 העלאות בחודש). היא מפרסמת את אותו תוצר כמו GitHub Pages,
  בלי <span dir="ltr"><code>/pr/</code></span> ו־<span dir="ltr"><code>/staging/</code></span>, ומוסיפה <span dir="ltr"><code>_headers</code></span> (בלי מטמון ל־<span dir="ltr"><code>sw.js</code></span> ולמניפסט העדכונים)
  ו־<span dir="ltr"><code>404.html</code></span> אמיתי.
- Cloudflare מגיש דף בלי ה־<span dir="ltr"><code>.html</code></span> שלו: <span dir="ltr"><code>/about.html</code></span> מפנה (308) ל־<span dir="ltr"><code>/about</code></span>. לכן הקישורים
  הקנוניים ומפת האתר נוקבים בנתיב בלי הסיומת. קישורים יחסיים שומרים על <span dir="ltr"><code>.html</code></span>: GitHub Pages
  והאפליקציה המותקנת פותחים אותם ישירות.
- קובץ ה־zip המלא של עדכון האפליקציה גדול ממגבלת 25 MiB לקובץ של Cloudflare, ולכן המניפסט של הייצור
  מפנה לאותו zip ב־GitHub Pages. הבנייה ניתנת לשחזור, כך שהעותקים בשני המארחים זהים.
- Pull Request **כן** מתפרסם בכתובת התצוגה המקדימה שלו, והתהליך מוסיף את הקישור כתגובה ב־PR. הוא נבנה
  מחדש בכל דחיפה ואינו מאונדקס.

תצוגה מקדימה רצה ב־<span dir="ltr"><code>navaid-pr.supino.org</code></span>, מקור אחר מזה של האפליקציה החיה, ולכן אינה יכולה לקרוא
את המסלולים השמורים, ההגדרות או מפתחות ה־BYOK/Drive של האפליקציה החיה. היא כן חולקת את המקור הזה עם
ה־staging ועם כל תצוגה מקדימה אחרת (האחסון של כל תצוגה מקדימה במרחב שמות משלו, וזה אינו גבול). לכן
פתחו תצוגה מקדימה כפי שהייתם מריצים את הענף מקומית — כלומר אחרי שהסתכלתם מה הוא עושה. אריחי המפה
אינם משותפים: תצוגה מקדימה מושכת אותם מהמראה שלנו, לעולם לא מ־<span dir="ltr"><code>flight-maps.com</code></span> (ראו [שכבות מפה](Map-Layers-he)).

## תהליך ענפים

כל שינוי מתחיל ב־Issue, נכתב בענף תכונה מ־<span dir="ltr"><code>dev</code></span> מעודכן, ונכנס ב־PR אל <span dir="ltr"><code>dev</code></span>.
אין לדחוף ישירות ל־<span dir="ltr"><code>main</code></span> או ל־<span dir="ltr"><code>dev</code></span>. קידום גרסה מ־<span dir="ltr"><code>dev</code></span> ל־<span dir="ltr"><code>main</code></span> מתבצע ב־PR
נפרד של המתחזקים.

## שלבי התהליך

1. <span dir="ltr"><code>lint</code></span> בודק תחביר לכל JavaScript ב־<span dir="ltr"><code>docs/app</code></span> וב־<span dir="ltr"><code>docs/i18n</code></span>, וכן ל־<span dir="ltr"><code>docs/sw.js</code></span>,
   ומאמת JSON/HTML/XML, איות וערכי cache-bust.
2. <span dir="ltr"><code>build</code></span> מרכיב ייצור ו־staging ומחליף <span dir="ltr"><code>?v=</code></span>, כתובות נתונים, גרסת סרגל ושם cache
   ב־SHA הקצר.
3. ה־artifact כולל תצוגות מקדימות של PR מאותו מאגר. בדיקות E2E בודקות את
   התצוגה לאחר השכתוב ואת התאמת ה־SHA.
4. הפריסה מפרסמת ייצור, staging ותצוגות מקדימות מתאימות. רשומת הפריסה ותגובת
   הבוט מציינות את ה־SHA שפורסם. PR ממאגר fork אינו מפורסם. להרשאות ותנאי
   ההפעלה המדויקים יש לעיין ב־workflow העדכני; התצוגה אינה מקור בדיקה מבודד.

בדיקות CI המלאות רצות מול שרת מקומי, מחולקות ל**שישה** חלקים (gated ע"י הבדיקה הנדרשת <span dir="ltr"><code>e2e</code></span>; ובפריסה <span dir="ltr"><code>e2e-deployed</code></span> באותה צורה) — בארבעה, כל חלק רץ 16-19 דקות מול תקרה של 20, ויום של מריצים איטיים קטע את כולם. בדיקות ה־artifact בודקות בנפרד את הבתים
לאחר השכתובים. rollback נעשה דרך Issue ו־PR מתוקן/הפוך, לא בדחיפה ישירה.

</div>
