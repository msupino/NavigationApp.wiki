<div dir="rtl">

🇬🇧 [English](LocalStorage-Schema)

# סכמת אחסון מקומי

כל המפתחות של האפליקציה מתחילים ב־<span dir="ltr"><code>navaid.*</code></span>. הרשימה הנאכפת נמצאת ב־
<span dir="ltr"><code>GDRIVE_SETTINGS_KEYS</code></span> וב־<span dir="ltr"><code>NOT_A_SYNCED_SETTING</code></span> בתוך
<span dir="ltr"><code>tests/settings-sync-allowlist.spec.js</code></span>, שסורק את קוד האפליקציה העדכני.

## משפחות עיקריות

- <span dir="ltr"><code>navaid.route</code></span>, <span dir="ltr"><code>navaid.routes</code></span>, <span dir="ltr"><code>navaid.view</code></span>, <span dir="ltr"><code>navaid.layer</code></span> — מסלול, ספרייה ומפה. **לא**
  השפה: איש אינו שומר שפה יותר, ו-<span dir="ltr"><code>navaid.lang</code></span> שנשאר מגרסה ישנה מתעלמים ממנו — ראו
  [ממשק דו-לשוני](Bilingual-UI-he).
- <span dir="ltr"><code>navaid.navlog</code></span> — הקלטים של טופס תכנון הטיסה: טבלת המטאורולוגיה, טבלת הסטיות, ורק ההגדרות
  שהטייס הקליד מעל ברירת המחדל. כל השאר נגזר מחדש בכל פעם, וזה מה שמאפשר לגובה שדה שלא נגעו בו
  לעקוב אחרי המסלול. מקומי למכשיר ולעולם אינו מסונכרן. <span dir="ltr"><code>navaid.navlogPos</code></span> הוא מיקום החלון, כמו
  כל <span dir="ltr"><code>*Pos</code></span> אחר. ראו [טופס תכנון טיסה](Planning-Form-he).
- <span dir="ltr"><code>navaid.followVerified</code></span> — מפתח החתימה שהמכשיר ראה עבור כל מטוס שאחריו עקב (עד 32), כך
  שקישור שממנו הוסר מפתח האימות אינו יכול להוריד צופה שכבר בדק חתימות. לעולם אינו מסונכרן.
- <span dir="ltr"><code>navaid.show*</code></span>, מפתחות צבע/גודל/שקיפות, <span dir="ltr"><code>navaid.navDataPrefix</code></span>,
  <span dir="ltr"><code>navaid.imsPwx</code></span>, <span dir="ltr"><code>navaid.sigwxOv</code></span>, <span dir="ltr"><code>navaid.wxTime</code></span> ומפתחות שדה הרוח — תצוגה ושכבות.
- <span dir="ltr"><code>navaid.pressureUnit</code></span> — inHg או hPa. מסונכרן עם שאר הגדרות הטייס.
- <span dir="ltr"><code>navaid.altSource</code></span>, <span dir="ltr"><code>navaid.brightness</code></span> — גובה לפי GPS או ברומטר, ובהירות המסך. מקומיים למכשיר:
  אם יש לטלפון ברומטר שמיש, וכמה בהיר צריך להיות המסך שלו בתא הזה, הן עובדות על הטלפון הזה.
- <span dir="ltr"><code>navaid.etd</code></span> — שעת ההמראה המתוכננת <span dir="ltr">{date, time}</span>, מקומית, משותפת לתכנית הטיסה ולטופס ההגשה. נשארת במכשיר: עובדה על טיסה אחת, לא הגדרה. <span dir="ltr"><code>navaid.etaZulu</code></span> — הצגת שעות ב-UTC (מסתנכרן).
- <span dir="ltr"><code>navaid.fpl.&lt;field&gt;</code></span>, <span dir="ltr"><code>navaid.aircraft</code></span>, <span dir="ltr"><code>navaid.aircraftProfiles</code></span>, <span dir="ltr"><code>navaid.profileVS</code></span> — פרופיל ותכנית טיסה (<span dir="ltr"><code>aircraftProfiles</code></span>: המטוסים שלכם, כל אחד אות קריאה, סוג והנתונים שלו).
  <span dir="ltr"><code>aisEmail</code></span> נשאר במכשיר כי הוא קובע את יעד ההגשה; <span dir="ltr"><code>replyTo</code></span> יכול להסתנכרן.
  התיבה אומרת זאת במקום: סימון **סנכרן גם הגדרות** מפרט את פרטי הטייס
  (שם, רישיון, טלפון) ואת פרופיל המטוס שמועלים, מפני ש"הגדרות" נקרא אחרת
  כשכבות ושקיפות.
- <span dir="ltr"><code>navaid.ai.*</code></span> — ספק/מודל/מפתח/כתובת. בחירת הספק והמודל יכולה להסתנכרן
  כאשר **סנכרן גם הגדרות** מופעל. מפתחות API וכתובת הבסיס נשארים במכשיר.
  סנכרון הגדרות המוצלח הבא מסיר מ-Drive עותק ישן של מפתח. ראו [עוזר AI](AI-Assistant-he).
- <span dir="ltr"><code>navaid.gistCache</code></span> — התצורה המרוחקת האחרונה שנראתה במכשיר, מוחלת באתחול כדי שהפריים
  הראשון כבר יהיה מוגדר. מקומית למכשיר: זהו עותק של קובץ מרוחק שנטען מחדש בכל טעינה.
- <span dir="ltr"><code>navaid.headingUp</code></span>, <span dir="ltr"><code>navaid.gpsFollow</code></span> — כפתורי הטיסה במפה (מגמה למעלה, נעילת מעקב),
  לכל מכשיר בנפרד.
- <span dir="ltr"><code>navaid.*Pos</code></span>, <span dir="ltr"><code>navaid.sec.*</code></span>, collapse/hint/search — גאומטריה ומצב UI מקומי.
- <span dir="ltr"><code>navaid.settingsSyncedAt</code></span>, <span dir="ltr"><code>navaid.settingsSnapshot</code></span>,
  <span dir="ltr"><code>navaid.settingsSnapKeys</code></span>, <span dir="ltr"><code>navaid.syncSettings</code></span> — ניהול סנכרון.
- <span dir="ltr"><code>navaid.followMeSession</code></span>, <span dir="ltr"><code>navaid.followMeCode</code></span> — הפעלת השיתוף החי (נושא, מפתח, קוד מטוס)
  והקוד שהוקלד לאחרונה. **לעולם אינם מסונכרנים**: ההפעלה היא הרשאה לצפות במטוס הזה עכשיו, לא
  העדפה, וסנכרון שלה היה מעמיד שני מכשירים על אותו נושא ומעביר את המפתח לכל מכשיר בחשבון. ראו
  [עקבו אחריי](Follow-Me-he).
- <span dir="ltr"><code>navaid.tourSeen</code></span> — סיור המפה כבר הוצג במכשיר הזה. מקומי למכשיר: טלפון חדש מקבל את הסיור גם הוא.
- <span dir="ltr"><code>navaid.liveTourSeen</code></span> — סיור הטיסה (הכפתורים שמוצגים כשהמיקום חי) כבר הוצג במכשיר הזה. מקומי למכשיר, כמו <span dir="ltr"><code>navaid.tourSeen</code></span>.
- <span dir="ltr"><code>navaid.notamModalSize</code></span> — הגודל שאליו נגרר חלון ה-NOTAM. גאומטריה מקומית למכשיר.
- <span dir="ltr"><code>navaid.notamListPos</code></span>, <span dir="ltr"><code>navaid.sigmetListPos</code></span>, <span dir="ltr"><code>navaid.airmetListPos</code></span> (כל אחד <span dir="ltr"><code>.en</code></span> / <span dir="ltr"><code>.he</code></span>) — היכן
  נגררו רשימות ה-NOTAM, ה-SIGMET וה-AIRMET. מקומי למכשיר, כמו כל <span dir="ltr"><code>*Pos</code></span>.
- <span dir="ltr"><code>navaid.inspSize</code></span> — גודל החלונית **לכל סוג חלונית** (נקודת ציון, קטע, שדה תעופה, בועה…). מקומי למכשיר.
- <span dir="ltr"><code>navaid.showSigmet</code></span>, <span dir="ltr"><code>navaid.showAdc</code></span> — שכבת ה-SIGMET במפה וסוג התרשים "תרשים שדה". מסונכרנים עם
  שאר מפתחות <span dir="ltr"><code>navaid.show*</code></span>.
- <span dir="ltr"><code>navaid.notamSeen</code></span> — מזהי NOTAM שכבר הוצגו במכשיר הזה, עם זמן ההצגה הראשונה, כדי שהרשימה תוכל לסמן מה **חדש**. מסומן בסגירת החלון; רשומות ישנות מ-<span dir="ltr"><code>notamSeenDays</code></span> (90 יום) נמחקות. מקומי למכשיר: מתעד מה הטייס הזה קרא.
- <span dir="ltr"><code>navaid.notamAlerts</code></span> — <span dir="ltr"><code>'1'</code></span> כשההגדרה **הודעה על NOTAM חדש במסלול שלי** פעילה (באפליקציה המותקנת). מקומי למכשיר: דורש אישור הודעות בטלפון הזה.
- <span dir="ltr"><code>navaid.notamAlertsAsked</code></span> — <span dir="ltr"><code>'1'</code></span> אחרי שהמכשיר הזה קיבל את ההצעה להפעיל התראות NOTAM, בכל תשובה. מקומי למכשיר.
- <span dir="ltr"><code>navaid.routeLibraryFilter</code></span> — איזה חלק מספריית המסלולים מוצג (<span dir="ltr"><code>all</code></span> / <span dir="ltr"><code>route</code></span> / <span dir="ltr"><code>gps</code></span>).
  בחירת תצוגה שנעשתה במכשיר הזה תוך חיפוש, לא הגדרה ששווה להעביר למכשיר אחר.
- <span dir="ltr"><code>navaid.selected</code></span>, <span dir="ltr"><code>navaid.fpOpen</code></span>, <span dir="ltr"><code>navaid.openChartModal</code></span> — מצב session זמני. כך גם
  <span dir="ltr"><code>navaid.buildNoticeFor</code></span> (על איזו גרסה כבר נאמר ללשונית הזו) ו-<span dir="ltr"><code>navaid.apkReloadedForBuild</code></span>
  (השומר שמונע לולאת רענון ב-APK): שניהם פר לשונית בכוונה, כדי שדף שאינו מצליח לקלוט גרסה חדשה
  ישאל פעם אחת ולא בכל בדיקה.
- <span dir="ltr"><code>navaid.otaInstalling</code></span> — מזהה החבילה שגרסת ה-iOS הארוזה מנסה כרגע להתקין, כך שחבילה שאינה
  עולה מנוסה פעם אחת בלבד. מקומי למכשיר, ונמחק ברגע שההתקנה הצליחה. ראו
  [לא מקוון ו-PWA](Offline-and-PWA-he).

בסנכרון הגדרות, <span dir="ltr"><code>null</code></span> הוא tombstone של מחיקה ומפתח חסר פירושו שאין מידע.
חותמות הזמן מונוטוניות, snapshot נכתב בסדר קבוע, קונפליקטים דורשים בחירת
המשתמש והחלה מרחוק היא הכול־או־כלום.

</div>
