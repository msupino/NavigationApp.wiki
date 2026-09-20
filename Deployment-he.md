<div dir="rtl">

🇬🇧 [English](Deployment)

# פריסה

NavAid הוא אתר סטטי שמורכב ומפורסם ל־GitHub Pages באמצעות
<bdi dir="ltr"><code>.github/workflows/deploy.yml</code></bdi>.

| יעד | כתובת |
| --- | --- |
| ייצור (<bdi dir="ltr"><code>main</code></bdi>) | https://navaid.supino.org/ |
| staging (<bdi dir="ltr"><code>dev</code></bdi>) | https://navaid.supino.org/staging/ |

הדומיין המותאם מוגדר ב־<bdi dir="ltr"><code>docs/CNAME</code></bdi>. הפריסה המהימנה ממפה את <bdi dir="ltr"><code>main/docs/</code></bdi>
לשורש ואת <bdi dir="ltr"><code>dev/docs/</code></bdi> ל־<bdi dir="ltr"><code>/staging/</code></bdi>.

Pull Request **כן** מתפרסם, בכתובת <bdi dir="ltr"><code>https://navaid.supino.org/pr/NNN/</code></bdi>, והתהליך
מוסיף את הקישור כתגובה ב־PR. הוא נבנה מחדש בכל דחיפה ואינו מאונדקס.

יש לקרוא את הכתובת הזו כ"הענף הזה, רץ על מקור הייצור". לתצוגה המקדימה יש מרחב שמות
משלה ב־<bdi dir="ltr"><code>localStorage</code></bdi> ואין לה service worker, אבל קידומת נתיב אינה גבול מקור: קוד
מאותו מקור עדיין יכול להגיע למסלולים השמורים, להגדרות ולמפתחות ה־BYOK/Drive של
האפליקציה החיה. פתחו תצוגה מקדימה כפי שהייתם מריצים את הענף מקומית — כלומר אחרי
שהסתכלתם מה הוא עושה. אריחי המפה הם הדבר היחיד שאינו משותף: תצוגה מקדימה מושכת אותם
מהמראה שלנו, לעולם לא מ־<bdi dir="ltr"><code>flight-maps.com</code></bdi> (ראו [שכבות מפה](Map-Layers-he)).

## תהליך ענפים

כל שינוי מתחיל ב־Issue, נכתב בענף תכונה מ־<bdi dir="ltr"><code>dev</code></bdi> מעודכן, ונכנס ב־PR אל <bdi dir="ltr"><code>dev</code></bdi>.
אין לדחוף ישירות ל־<bdi dir="ltr"><code>main</code></bdi> או ל־<bdi dir="ltr"><code>dev</code></bdi>. קידום גרסה מ־<bdi dir="ltr"><code>dev</code></bdi> ל־<bdi dir="ltr"><code>main</code></bdi> מתבצע ב־PR
נפרד של המתחזקים.

## שלבי התהליך

1. <bdi dir="ltr"><code>lint</code></bdi> בודק תחביר לכל JavaScript ב־<bdi dir="ltr"><code>docs/app</code></bdi> וב־<bdi dir="ltr"><code>docs/i18n</code></bdi>, וכן ל־<bdi dir="ltr"><code>docs/sw.js</code></bdi>,
   ומאמת JSON/HTML/XML, איות וערכי cache-bust.
2. <bdi dir="ltr"><code>build</code></bdi> מרכיב ייצור ו־staging ומחליף <bdi dir="ltr"><code>?v=</code></bdi>, כתובות נתונים, גרסת סרגל ושם cache
   ב־SHA הקצר.
3. ה־artifact כולל תצוגות מקדימות של PR מאותו מאגר. בדיקות E2E בודקות את
   התצוגה לאחר השכתוב ואת התאמת ה־SHA.
4. הפריסה מפרסמת ייצור, staging ותצוגות מקדימות מתאימות. רשומת הפריסה ותגובת
   הבוט מציינות את ה־SHA שפורסם. PR ממאגר fork אינו מפורסם. להרשאות ותנאי
   ההפעלה המדויקים יש לעיין ב־workflow העדכני; התצוגה אינה מקור בדיקה מבודד.

בדיקות CI המלאות רצות מול שרת מקומי. בדיקות ה־artifact בודקות בנפרד את הבתים
לאחר השכתובים. rollback נעשה דרך Issue ו־PR מתוקן/הפוך, לא בדחיפה ישירה.

</div>
