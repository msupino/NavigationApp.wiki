<div dir="rtl">

# הגדרות ושימור מידע

כל מה ש-NavAid זוכר בין הפעלות נמצא ב-`localStorage` תחת הקידומת `navaid.*`. אין שרת, אין חשבון, אין עוגיות — הכל במכשיר שלכם.

## מה נשמר

| מפתח | סוג | מטרה |
| --- | --- | --- |
| `navaid.route` | JSON | נקודות ציון, קטעים, הערות — המסלול המלא |
| `navaid.lang` | `"he"` / `"en"` | השפה שנבחרה |
| `navaid.layer` | string | שכבת בסיס (CVFR / ניווט / גובה נמוך / מסוקים / לווין / OpenStreetMap) |
| `navaid.bearing` | number | סיבוב המפה במעלות |
| `navaid.toolbarPos` | `{ x, y }` | מיקום סרגל הכלים |
| `navaid.toolbarCollapsed` | `"0"` / `"1"` | מצב כיווץ סרגל הכלים |
| `navaid.sec.<id>` | `"0"` / `"1"` | מצב פתיחה/סגירה של כל קטע בסרגל |
| `navaid.yellowAlpha` | number | שקיפות רקע התווית (0..1) |
| `navaid.mapOpacity` | number | בהירות שכבת הבסיס (0.1..1) |
| `navaid.wpSize` | number | גודל סמלי נקודות ציון (0.6..2.0) |
| `navaid.legArrowSize` | number | גודל סימוני מידע על קטעים (0.3..2.0) |
| `navaid.magVar` | number | נטייה מגנטית (ערך שנוסף לאמיתי, ±30°) |
| `navaid.showNavWP` | `"0"` / `"1"` | הצגת נקודות נתיב VFR |
| `navaid.showAirfields` | `"0"` / `"1"` | הצגת שדות תעופה |
| `navaid.showWpNames` | `"0"` / `"1"` | הצגת שמות נקודות ציון |
| `navaid.wpNameAngle` | `"0"` / `"90"` / `"180"` / `"270"` | סיבוב תוויות שמות נקודות ציון |
| `navaid.showReturn` | `"0"` / `"1"` | הצגת מסלול חזור |
| `navaid.showMidLeg` | `"0"` / `"1"` | הצגת מרחק קטע |
| `navaid.highlightDiff` | `"0"` / `"1"` | הדגשת שינויי גובה/מהירות |

## מה **לא** נשמר

- מצב חלון (תוכנית טיסה, בורר כיוון)
- מצב הוספה (נקודת ציון / הערה)
- דפיות מבוא"ם (קבצי מאגר)

## מידע זמני

נקודת הציון הנבחרת נשמרת ב-`sessionStorage` (מפתח `navaid.selected`) לפני החלפת שפה או רענון הדף, ומשוחזרת לאחר טעינה מחדש.

## איפוס

מחיקת כל נתוני NavAid:
```js
Object.keys(localStorage).filter(k => k.startsWith('navaid.')).forEach(k => localStorage.removeItem(k));
location.reload();
```

## מכסות

אם `localStorage` מלא, שמירה נכשלת בשקט — ראו [issue #80](https://github.com/msupino/NavigationApp/issues/80). ייצאו JSON מעת לעת לגיבוי.

## יבוא במכשיר אחר

1. **ייצוא** JSON במקור.
2. העברת הקובץ (AirDrop, דוא"ל).
3. **יבוא** במכשיר היעד.

</div>
