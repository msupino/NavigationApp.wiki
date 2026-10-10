<div dir="rtl">

🇬🇧 [English](Deployment)

# פריסה

NavAid הוא אתר סטטי שמורכב ומפורסם ל־GitHub Pages באמצעות
<span dir="ltr"><code>.github/workflows/deploy.yml</code></span>.

| יעד | כתובת |
| --- | --- |
| ייצור (<span dir="ltr"><code>main</code></span>) | https://navaid.supino.org/ |
| staging (<span dir="ltr"><code>dev</code></span>) | https://navaid.supino.org/staging/ |

הדומיין המותאם מוגדר ב־<span dir="ltr"><code>docs/CNAME</code></span>. הפריסה המהימנה ממפה את <span dir="ltr"><code>main/docs/</code></span>
לשורש ואת <span dir="ltr"><code>dev/docs/</code></span> ל־<span dir="ltr"><code>/staging/</code></span>.

Pull Request **כן** מתפרסם, בכתובת <span dir="ltr"><code>https://navaid.supino.org/pr/NNN/</code></span>, והתהליך
מוסיף את הקישור כתגובה ב־PR. הוא נבנה מחדש בכל דחיפה ואינו מאונדקס.

יש לקרוא את הכתובת הזו כ"הענף הזה, רץ על מקור הייצור". לתצוגה המקדימה יש מרחב שמות
משלה ב־<span dir="ltr"><code>localStorage</code></span> ואין לה service worker, אבל קידומת נתיב אינה גבול מקור: קוד
מאותו מקור עדיין יכול להגיע למסלולים השמורים, להגדרות ולמפתחות ה־BYOK/Drive של
האפליקציה החיה. פתחו תצוגה מקדימה כפי שהייתם מריצים את הענף מקומית — כלומר אחרי
שהסתכלתם מה הוא עושה. אריחי המפה הם הדבר היחיד שאינו משותף: תצוגה מקדימה מושכת אותם
מהמראה שלנו, לעולם לא מ־<span dir="ltr"><code>flight-maps.com</code></span> (ראו [שכבות מפה](Map-Layers-he)).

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
