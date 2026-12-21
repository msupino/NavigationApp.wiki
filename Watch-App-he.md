<div dir="rtl">

🇬🇧 [English](Watch-App)

# אפליקציית השעון

ל-NavAid יש אפליקציית שעון ל-**Wear OS** (למשל Pixel Watch, מותקנת מ-Google Play) ול-**Apple Watch**
(מגיעה עם אפליקציית ה-iPhone). הטלפון מנווט; השעון מציג את זה על פרק היד.

## מה הטלפון שולח

- **המסלול** נשלח מיד כשהוא נוצר, משתנה או נמחק, בהפעלת האפליקציה וכשהמפה על המסך מתחלפת — גם
  כש**מיקום** כבוי. מסלול ריק מנקה את השעון.
- **המיקום החי**, נקודת הציון הבאה והזמנים נשלחים כל עוד מיקום מוצג: מיקום, הקלטה או הסימולטור.
- **המפה** שנבחרה בטלפון, ומראה המסלול (להלן).

## הכרטיס

כשאין שום דבר מהטלפון, השעון נפתח על המפה במקום (ה-GPS שלו והמסלול האחרון), ועובר לכרטיס כשהטלפון
מתחיל לשלוח. הכרטיס, בדרך כלל העמוד הראשון: חץ לנקודת הציון הבאה ביחס למסלול הטיסה, שמה ו-n מתוך m, המרחק והכיוון, הזמן אליה
(סופר לאחור בעצמו) וה-ETA (Z), GS וגובה מול התוכנית, והיעד. נתונים בני יותר מ-20 שניות מעומעמים עם
גילם; אחרי 60 שניות הכרטיס מציג **אין נתונים מהטלפון**. מחוץ למסלול — הוא אומר זאת. אנגלית ועברית.

## המפה

החליקו מהכרטיס למפה: המפה מתחת למסלול, כלי הטיס ונקודת הציון הבאה בטבעת. למעלה: מסלול טיסה ושעון
הקטע. למטה: נקודת הציון הבאה (הקשה עליה פותחת את הכרטיס).

- **מסלול-למעלה או צפון-למעלה** (כפתור למעלה משמאל). בצפון-למעלה כלי הטיס מסתובב לפי מסלול הטיסה.
- **טווח** (כפתור באמצע מימין): <span dir="ltr"><code>Auto</code></span> → <span dir="ltr"><code>5 NM</code></span> → <span dir="ltr"><code>10 NM</code></span> → <span dir="ltr"><code>20 NM</code></span> → <span dir="ltr"><code>Auto</code></span>. גם הכתר מגדיל, ו**הקשה כפולה** מגדילה
  צעד אחד (חצי מהטווח). הקטנה — בכתר או בכפתור הטווח.
- **מפות**: כמו בטלפון — CVFR, Navigation, Low Alt, Helicopters, Satellite או OpenStreetMap. המפות
  מגיעות עד <span dir="ltr"><code>1 NM</code></span>; **Satellite** ממשיך עד <span dir="ltr"><code>0.1 NM</code></span>, מספיק קרוב למסלולי המראה ולמסלולי הסעה.
- **אריחים**: מסדרון המסלול של המפות של NavAid נטען מראש כשהמסלול מגיע, ונשמר בשעון לטיסה בלי קליטה.
  Satellite ו-OpenStreetMap טוענים רק מה שעל המסך, ולכן צריכים חיבור, ומציגים את הקרדיט שלהם.
- **הכפתורים דועכים** 3 שניות אחרי הנגיעה האחרונה; הקשה מחזירה אותם. הם נשארים כש-TalkBack או
  VoiceOver פעילים, וכפתור המרכוז (אחרי גרירת המפה) לעולם אינו דועך.
- **ה-GPS של Apple Watch עצמו**: כשהטלפון לא שולח מיקום, ה-GPS של השעון ממרכז את המפה (רק כשהאפליקציה
  על המסך; ההרשאה נדרשת בפעם הראשונה).
- **מגנטי או אמיתי**: מסלול הטיסה במפה והכיוון בכרטיס מציינים מה הם
  (<span dir="ltr">083°M</span> / <span dir="ltr">088°T</span>), מגנטי כברירת מחדל כמו בטלפון. **הקשה** על מסלול הטיסה,
  או על המרחק והכיוון בכרטיס, מחליפה; השעון זוכר את הבחירה לשניהם. עם ה-GPS של השעון עצמו המסלול
  הופך למגנטי לפי הסטייה האחרונה שהטלפון שלח (Pixel Watch: מודל מגנטי משלו אם הטלפון עוד לא שלח);
  עד אז הוא מוצג באמיתי.

## עמודים נוספים

ממשיכים להחליק אחרי המפה; במפה עצמה (שם גרירה מזיזה את המפה) מקישים על כפתור **‹** בפינה התחתונה,
או על נקודות העמודים.

- **מחוון מסלול.** הכיוון הרצוי של הקטע (<span dir="ltr">DTK</span>), מחוג על פני חמש נקודות לכל צד
  (<span dir="ltr">2 NM</span> בסוף הסקאלה) שמראה איפה הקטע — טסים לכיוונו — והמרחק מהקטע עם הצד שבו אתם
  (<span dir="ltr">XTK 0.4 NM R</span>). מתחת: כיוון הטיסה וכמה אתם מעל או מתחת לגובה המתוכנן, ושטח אסור
  או מוגבל שאתם בתוכו או בדרך אליו.
- **תדר, מזג אוויר, זמנים.** התדר לקטע הזה והחלפת התדר הבאה (**אחר כך <span dir="ltr">120.50</span>
  ב-BAZRA**), המגדל וה-ATIS של היעד; ה-METAR של היעד (רוח במגנטי, ראות, תקרה), המסלול שהרוח מעדיפה ורוח
  הצד עליו — בכתום כשזה מתחת למינימום שלכם; מתי המראתם וכמה זמן אתם באוויר, מתי בדיקת הדלק הבאה, והטיסות
  האחרונות.
- **הסטה.** שלושת שדות התעופה הקרובים, עם כיוון, מרחק וזמן במהירות הקרקע שלכם. הקשה על שדה, אישור,
  והטלפון מסיט את המסלול ישירות אליו, בדיוק כמו כפתור **הסטה** שלו.

הטלפון מחשב את כל זה ושולח עם כל מיקום; השעון רק מציג.

## התראות

השעון רוטט, עם שורת טקסט מעל העמוד שמוצג:

- כדקה לפני כל נקודת ציון, ושוב כשהנקודה הבאה נעשית פעילה;
- כשאתם יותר מ-<span dir="ltr">200 ft</span> מהגובה המתוכנן במשך 15 שניות (באוויר);
- כשאתם יוצאים מהמסלול;
- לפני כניסה לשטח אסור או מוגבל בגובה שלכם (שתי דקות קדימה בכיוון הטיסה), או כשאתם בתוכו;
- כל 30 דקות באוויר, לבדוק דלק או להחליף מכל.

אזהרות (שטח אווירי, גובה, יציאה מהמסלול) רוטטות חזק יותר מתזכורות. כל התראה מגיעה פעם אחת.

## המראה, מה-gist

מראה המסלול בשעון, והספים של ההתראות, הם הגדרות ב-gist, כך ששינוי מגיע לשעון בלי גרסה חדשה בחנות:

| הגדרה | ברירת מחדל |
| --- | --- |
| <span dir="ltr"><code>watchRouteColor</code></span>, <span dir="ltr"><code>watchRouteWidthPx</code></span> | <span dir="ltr"><code>#00ff00</code></span>, 5 |
| <span dir="ltr"><code>watchWaypointColor</code></span>, <span dir="ltr"><code>watchWaypointRadiusPx</code></span> | <span dir="ltr"><code>#00ff00</code></span>, 6 |
| <span dir="ltr"><code>watchWaypointOutlineColor</code></span>, <span dir="ltr"><code>watchWaypointOutlinePx</code></span> | <span dir="ltr"><code>#000000</code></span>, 3 (0 = בלי קו מתאר) |
| <span dir="ltr"><code>watchNextWaypointColor</code></span>, <span dir="ltr"><code>watchNextWaypointRadiusPx</code></span>, <span dir="ltr"><code>watchNextRingColor</code></span> | <span dir="ltr"><code>#ffffff</code></span>, 9, <span dir="ltr"><code>#00ff00</code></span> |
| <span dir="ltr"><code>watchOwnshipColor</code></span> | <span dir="ltr"><code>#0b62d6</code></span> |
| <span dir="ltr"><code>watchChartDim</code></span> | 0.25 (0 = בלי) |
| <span dir="ltr"><code>watchAlertWpAheadSec</code></span> | 60 שניות לפני נקודת ציון (0 = כבוי) |
| <span dir="ltr"><code>watchAlertAltDevFt</code></span>, <span dir="ltr"><code>watchAlertAltDevSec</code></span> | <span dir="ltr">200 ft</span>, במשך 15 שניות (0 = כבוי) |
| <span dir="ltr"><code>watchFuelReminderMin</code></span> | 30 דקות (0 = כבוי) |
| <span dir="ltr"><code>watchAirspaceLookaheadSec</code></span> | 120 שניות קדימה (0 = רק בתוכו) |
| <span dir="ltr"><code>watchMinCeilingFt</code></span>, <span dir="ltr"><code>watchMinVisKm</code></span>, <span dir="ltr"><code>watchMaxCrosswindKt</code></span> | <span dir="ltr">1500 ft</span>, <span dir="ltr">5 km</span>, <span dir="ltr">15 kt</span>: מזג האוויר ביעד בכתום |
| <span dir="ltr"><code>watchTakeoffKt</code></span>, <span dir="ltr"><code>watchLandingKt</code></span>, <span dir="ltr"><code>watchLandingSec</code></span> | שעון הטיסה: מתחיל מעל <span dir="ltr">40 kt</span>, נעצר מתחת ל-<span dir="ltr">30 kt</span> במשך 30 שניות |
| <span dir="ltr"><code>watchLogFieldNm</code></span> | <span dir="ltr">3 NM</span>: המראה או נחיתה קרוב כל כך לשדה נרשמות בו |

<span dir="ltr"><code>featureWear</code></span> מכבה את השליחה מהטלפון לשעון.

התראות בטיסה עדיין מגיעות לכל שעון מחובר כהתראות רגילות; ראו
[הקלטת מסלול GPS](GPS-Track-Recording-he#התראות-בטיסה).

</div>
