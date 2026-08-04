<div dir="rtl">

🇬🇧 [English](Deployment)

# פריסה

NavAid הוא אתר סטטי שמורכב ומפורסם ל־GitHub Pages באמצעות
`.github/workflows/deploy.yml`.

| יעד | כתובת |
| --- | --- |
| ייצור (`main`) | https://navaid.supino.org/ |
| staging (`dev`) | https://navaid.supino.org/staging/ |

הדומיין המותאם מוגדר ב־`docs/CNAME`. הפריסה המהימנה ממפה את `main/docs/`
לשורש ואת `dev/docs/` ל־`/staging/`.

ל־Pull Request אין תצוגה מקדימה ציבורית שניתנת להרצה. ראש ה־PR נוסף רק
ל־artifact של הריצה תחת `/pr/NNN/`, מוגש מ־`127.0.0.1` לבדיקות Playwright,
ו־Pages אינו מופעל. כך קוד שטרם נבדק אינו חולק `localStorage`, service worker
או caches עם אתר הייצור.

## תהליך ענפים

כל שינוי מתחיל ב־Issue, נכתב בענף תכונה מ־`dev` מעודכן, ונכנס ב־PR אל `dev`.
אין לדחוף ישירות ל־`main` או ל־`dev`. קידום גרסה מ־`dev` ל־`main` מתבצע ב־PR
נפרד של המתחזקים.

## שלבי התהליך

1. `lint` בודק תחביר לכל JavaScript ב־`docs/app` וב־`docs/i18n`, וכן ל־`docs/sw.js`,
   ומאמת JSON/HTML/XML, איות וערכי cache-bust.
2. `build` מרכיב ייצור ו־staging ומחליף `?v=`, כתובות נתונים, גרסת סרגל ושם cache
   ב־SHA הקצר.
3. ב־PR נבנה artifact מקומי בלבד; ההרשאות לקריאה בלבד ופרטי checkout אינם נשמרים.
4. בריצה מהימנה שאינה PR, `deploy` מקבל רק `pages: write` ו־`id-token: write`
   ומפרסם באמצעות `actions/deploy-pages`.

בדיקות CI המלאות רצות מול שרת מקומי. בדיקות ה־artifact בודקות בנפרד את הבתים
לאחר השכתובים. rollback נעשה דרך Issue ו־PR מתוקן/הפוך, לא בדחיפה ישירה.

</div>
