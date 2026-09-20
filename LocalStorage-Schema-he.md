<div dir="rtl">

🇬🇧 [English](LocalStorage-Schema)

# סכמת אחסון מקומי

כל המפתחות של האפליקציה מתחילים ב־<bdi dir="ltr"><code>navaid.*</code></bdi>. הרשימה הנאכפת נמצאת ב־
<bdi dir="ltr"><code>GDRIVE_SETTINGS_KEYS</code></bdi> וב־<bdi dir="ltr"><code>NOT_A_SYNCED_SETTING</code></bdi> בתוך
<bdi dir="ltr"><code>tests/settings-sync-allowlist.spec.js</code></bdi>, שסורק את קוד האפליקציה העדכני.

## משפחות עיקריות

- <bdi dir="ltr"><code>navaid.route</code></bdi>, <bdi dir="ltr"><code>navaid.routes</code></bdi>, <bdi dir="ltr"><code>navaid.view</code></bdi>, <bdi dir="ltr"><code>navaid.layer</code></bdi> — מסלול, ספרייה ומפה. **לא**
  השפה: איש אינו שומר שפה יותר, ו-<bdi dir="ltr"><code>navaid.lang</code></bdi> שנשאר מגרסה ישנה מתעלמים ממנו — ראו
  [ממשק דו-לשוני](Bilingual-UI-he).
- <bdi dir="ltr"><code>navaid.navlog</code></bdi> — הקלטים של טופס תכנון הטיסה: טבלת המטאורולוגיה, טבלת הסטיות, ורק ההגדרות
  שהטייס הקליד מעל ברירת המחדל. כל השאר נגזר מחדש בכל פעם, וזה מה שמאפשר לגובה שדה שלא נגעו בו
  לעקוב אחרי המסלול. מקומי למכשיר ולעולם אינו מסונכרן. <bdi dir="ltr"><code>navaid.navlogPos</code></bdi> הוא מיקום החלון, כמו
  כל <bdi dir="ltr"><code>*Pos</code></bdi> אחר. ראו [טופס תכנון טיסה](Planning-Form-he).
- <bdi dir="ltr"><code>navaid.followVerified</code></bdi> — מפתח החתימה שהמכשיר ראה עבור כל מטוס שאחריו עקב (עד 32), כך
  שקישור שממנו הוסר מפתח האימות אינו יכול להוריד צופה שכבר בדק חתימות. לעולם אינו מסונכרן.
- <bdi dir="ltr"><code>navaid.show*</code></bdi>, מפתחות צבע/גודל/שקיפות, <bdi dir="ltr"><code>navaid.navDataPrefix</code></bdi>,
  <bdi dir="ltr"><code>navaid.imsPwx</code></bdi>, <bdi dir="ltr"><code>navaid.sigwxOv</code></bdi>, <bdi dir="ltr"><code>navaid.wxTime</code></bdi> ומפתחות שדה הרוח — תצוגה ושכבות.
- <bdi dir="ltr"><code>navaid.fpl.&lt;field&gt;</code></bdi>, <bdi dir="ltr"><code>navaid.aircraft</code></bdi>, <bdi dir="ltr"><code>navaid.profileVS</code></bdi> — פרופיל ותכנית טיסה.
  <bdi dir="ltr"><code>aisEmail</code></bdi> נשאר במכשיר כי הוא קובע את יעד ההגשה; <bdi dir="ltr"><code>replyTo</code></bdi> יכול להסתנכרן.
  התיבה אומרת זאת במקום: סימון **סנכרן גם הגדרות** מפרט את פרטי הטייס
  (שם, רישיון, טלפון) ואת פרופיל המטוס שמועלים, מפני ש"הגדרות" נקרא אחרת
  כשכבות ואטימות.
- <bdi dir="ltr"><code>navaid.ai.*</code></bdi> — ספק/מודל/מפתח/כתובת. בחירת הספק והמודל יכולה להסתנכרן
  כאשר **סנכרן גם הגדרות** מופעל. מפתחות API וכתובת הבסיס נשארים במכשיר.
  סנכרון הגדרות המוצלח הבא מסיר מ-Drive עותק ישן של מפתח. ראו [עוזר AI](AI-Assistant-he).
- <bdi dir="ltr"><code>navaid.gistCache</code></bdi> — התצורה המרוחקת האחרונה שנראתה במכשיר, מוחלת באתחול כדי שהפריים
  הראשון כבר יהיה מוגדר. מקומית למכשיר: זהו עותק של קובץ מרוחק שנטען מחדש בכל טעינה.
- <bdi dir="ltr"><code>navaid.headingUp</code></bdi>, <bdi dir="ltr"><code>navaid.gpsFollow</code></bdi> — כפתורי הטיסה במפה (מגמה למעלה, נעילת מעקב),
  לכל מכשיר בנפרד.
- <bdi dir="ltr"><code>navaid.*Pos</code></bdi>, <bdi dir="ltr"><code>navaid.sec.*</code></bdi>, collapse/hint/search — גאומטריה ומצב UI מקומי.
- <bdi dir="ltr"><code>navaid.settingsSyncedAt</code></bdi>, <bdi dir="ltr"><code>navaid.settingsSnapshot</code></bdi>,
  <bdi dir="ltr"><code>navaid.settingsSnapKeys</code></bdi>, <bdi dir="ltr"><code>navaid.syncSettings</code></bdi> — ניהול סנכרון.
- <bdi dir="ltr"><code>navaid.followMeSession</code></bdi>, <bdi dir="ltr"><code>navaid.followMeCode</code></bdi> — הפעלת השיתוף החי (נושא, מפתח, קוד מטוס)
  והקוד שהוקלד לאחרונה. **לעולם אינם מסונכרנים**: ההפעלה היא הרשאה לצפות במטוס הזה עכשיו, לא
  העדפה, וסנכרון שלה היה מעמיד שני מכשירים על אותו נושא ומעביר את המפתח לכל מכשיר בחשבון. ראו
  [עקבו אחריי](Follow-Me-he).
- <bdi dir="ltr"><code>navaid.notamModalSize</code></bdi> — הגודל שאליו נגרר חלון ה-NOTAM. גאומטריה מקומית למכשיר.
- <bdi dir="ltr"><code>navaid.notamSeen</code></bdi> — מזהי NOTAM שכבר הוצגו במכשיר הזה, עם זמן ההצגה הראשונה, כדי שהרשימה תוכל לסמן מה **חדש**. מסומן בסגירת החלון; רשומות ישנות מ-<bdi dir="ltr"><code>notamSeenDays</code></bdi> (90 יום) נמחקות. מקומי למכשיר: מתעד מה הטייס הזה קרא.
- <bdi dir="ltr"><code>navaid.routeLibraryFilter</code></bdi> — איזה חלק מספריית המסלולים מוצג (<bdi dir="ltr"><code>all</code></bdi> / <bdi dir="ltr"><code>route</code></bdi> / <bdi dir="ltr"><code>gps</code></bdi>).
  בחירת תצוגה שנעשתה במכשיר הזה תוך חיפוש, לא הגדרה ששווה להעביר למכשיר אחר.
- <bdi dir="ltr"><code>navaid.selected</code></bdi>, <bdi dir="ltr"><code>navaid.fpOpen</code></bdi>, <bdi dir="ltr"><code>navaid.openChartModal</code></bdi> — מצב session זמני. כך גם
  <bdi dir="ltr"><code>navaid.buildNoticeFor</code></bdi> (על איזו גרסה כבר נאמר ללשונית הזו) ו-<bdi dir="ltr"><code>navaid.apkReloadedForBuild</code></bdi>
  (השומר שמונע לולאת רענון ב-APK): שניהם פר לשונית בכוונה, כדי שדף שאינו מצליח לקלוט גרסה חדשה
  ישאל פעם אחת ולא בכל בדיקה.
- <bdi dir="ltr"><code>navaid.otaInstalling</code></bdi> — מזהה החבילה שגרסת ה-iOS הארוזה מנסה כרגע להתקין, כך שחבילה שאינה
  עולה מנוסה פעם אחת בלבד. מקומי למכשיר, ונמחק ברגע שההתקנה הצליחה. ראו
  [לא מקוון ו-PWA](Offline-and-PWA-he).

בסנכרון הגדרות, <bdi dir="ltr"><code>null</code></bdi> הוא tombstone של מחיקה ומפתח חסר פירושו שאין מידע.
חותמות הזמן מונוטוניות, snapshot נכתב בסדר קבוע, קונפליקטים דורשים בחירת
המשתמש והחלה מרחוק היא הכול־או־כלום.

</div>
