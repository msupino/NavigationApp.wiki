<div dir="rtl">

🇬🇧 [English](LocalStorage-Schema)

# סכמת אחסון מקומי

כל המפתחות של האפליקציה מתחילים ב־`navaid.*`. הרשימה הנאכפת נמצאת ב־
`GDRIVE_SETTINGS_KEYS` וב־`NOT_A_SYNCED_SETTING` בתוך
`tests/settings-sync-allowlist.spec.js`, שסורק את קוד האפליקציה העדכני.

## משפחות עיקריות

- `navaid.route`, `navaid.routes`, `navaid.view`, `navaid.layer`, `navaid.lang` — מסלול, ספרייה ומפה.
- `navaid.show*`, מפתחות צבע/גודל/שקיפות, `navaid.navDataPrefix`,
  `navaid.imsPwx`, `navaid.sigwxOv`, `navaid.wxTime` ומפתחות שדה הרוח — תצוגה ושכבות.
- `navaid.fpl.<field>`, `navaid.aircraft`, `navaid.profileVS` — פרופיל ותכנית טיסה.
  `aisEmail` נשאר במכשיר כי הוא קובע את יעד ההגשה; `replyTo` יכול להסתנכרן.
- `navaid.ai.*` — ספק/מודל/מפתח/כתובת. **כתובת הבסיס** נשארת במכשיר (היא קובעת לאן
  נשלחים הנתונים), אבל הספק, המודל **והמפתחות נמצאים ברשימת סנכרון ההגדרות** — הפעלת
  "סנכרן גם הגדרות" מעלה את מפתחות ה-API שלכם ל-Drive. ראו [עוזר AI](AI-Assistant-he).
- `navaid.gistCache` — התצורה המרוחקת האחרונה שנראתה במכשיר, מוחלת באתחול כדי שהפריים
  הראשון כבר יהיה מוגדר. מקומית למכשיר: זהו עותק של קובץ מרוחק שנטען מחדש בכל טעינה.
- `navaid.headingUp`, `navaid.gpsFollow` — כפתורי הטיסה במפה (מגמה למעלה, נעילת מעקב),
  לכל מכשיר בנפרד.
- `navaid.*Pos`, `navaid.sec.*`, collapse/hint/search — גאומטריה ומצב UI מקומי.
- `navaid.settingsSyncedAt`, `navaid.settingsSnapshot`,
  `navaid.settingsSnapKeys`, `navaid.syncSettings` — ניהול סנכרון.
- `navaid.selected`, `navaid.fpOpen`, `navaid.openChartModal` — מצב session זמני.

בסנכרון הגדרות, `null` הוא tombstone של מחיקה ומפתח חסר פירושו שאין מידע.
חותמות הזמן מונוטוניות, snapshot נכתב בסדר קבוע, קונפליקטים דורשים בחירת
המשתמש והחלה מרחוק היא הכול־או־כלום.

</div>
