<div dir="rtl">

🇬🇧 [English](LocalStorage-Schema)

# סכמת LocalStorage

NavAid שומר הכול תחת קידומת המפתח `navaid.*`. אין אחסון אחר (אין IndexedDB, אין עוגיות).

## מפתחות

| מפתח | טיפוס | ברירת מחדל | הערות |
| --- | --- | --- | --- |
| `navaid.route` | מחרוזת JSON | `null` | מצב המסלול המלא: `{ waypoints, legs, notes }`. |
| `navaid.lang` | `"he"` / `"en"` | `"he"` | השפה האחרונה שנבחרה. |
| `navaid.layer` | מחרוזת | `"CVFR"` | שכבת בסיס. |
| `navaid.bearing` | מחרוזת מספר | `"0"` | סיבוב המפה במעלות. |
| `navaid.toolbarPos` | JSON `{ x, y }` | — | מיקום סרגל הכלים על המסך. |
| `navaid.toolbarCollapsed` | `"0"` / `"1"` | `"1"` בטלפונים, `"0"` במחשב | מצב כיווץ סרגל הכלים. |
| `navaid.yellowAlpha` | מחרוזת מספר | `"1"` | אטימות רקע תווית 0..1. |
| `navaid.mapOpacity` | מחרוזת מספר | `"1"` | בהירות מפת בסיס 0.1..1 על המסך ובייצוא PNG. |
| `navaid.wpSize` | מחרוזת מספר | `"1"` | מכפיל עיגול/שם נקודה 0.6..2.0. |
| `navaid.legArrowSize` | מחרוזת מספר | `"1"` | מכפיל גודל סמן מידע רגל 0.3..2.0. |
| `navaid.showNavWP` | `"0"` / `"1"` | `"1"` | מתג "Show Navigation Waypoints". |
| `navaid.showAirfields` | `"0"` / `"1"` | `"1"` | מתג "Show Airfields". |
| `navaid.showVor` | `"0"` / `"1"` | `"0"` | מתג שכבת סמני "Show VOR stations". קריאות Radial/DME יכולות לעבוד גם כשהסמנים מוסתרים. |
| `navaid.vorRef` | מחרוזת | `null` | מזהה VOR ייחוס גלובלי למפה, לחוצץ ולקריאות Radial/DME בתוכנית הטיסה. מוסר כשאין VOR נבחר. |
| `navaid.showFreqChanges` | `"0"` / `"1"` | `"1"` | שכבת "Show/Add Freq Changes" וקריאות הברק המקושרות. מחליף את `navaid.showCommChange` הישן; ערכי כבוי ישנים מתעלמים. |
| `navaid.showWpNames` | `"0"` / `"1"` | `"1"` | מתג "Show Waypoint names". |
| `navaid.wpNameAngle` | `"0"` / `"90"` / `"180"` / `"270"` | `"0"` | סיבוב תוויות שם נקודה במעלות (מסובב בכפתור ⟳). |
| `navaid.showReturn` | `"0"` / `"1"` | `"0"` | מתג "Show return path". |
| `navaid.showMidLeg` | `"0"` / `"1"` | `"0"` | מתג "Show leg dist". |
| `navaid.highlightDiff` | `"0"` / `"1"` | `"0"` | מתג "Highlight alt/speed diff". |
| `navaid.sec.<id>` | `"0"` / `"1"` | `"0"` | מצב הרחבה/כיווץ לכל קטע. `<id>` הוא אחד מ-`build`, `view`, `display`, `charts`, `export`, `print`. אקורדיון: פתיחת קטע אחד מגדירה את האחרים ל-`"0"`. |
| `navaid.pageOrient` | `"portrait"` / `"landscape"` | `"portrait"` | כיוון עמוד הדפסה, מתהפך דרך כפתור ▭/▯ ליד A3 / A4. נשמר בכל היפוך; משוחזר באתחול. |
| `navaid.aircraft` | JSON `{ gph, taxiGal }` | `{ gph: 8, taxiGal: 1.1 }` | הגדרות מחשבון דלק. ממולא משדות Gallons per Hour + Taxi/T.O. (gal) במודאל תוכנית הטיסה. |
| `navaid.fpPos` | JSON `{ x, y }` | — | מיקום מודאל תוכנית הטיסה על המסך (נגרר דרך שורת הכותרת). |
| `navaid.commFreqOverrides` | JSON `{ [callSignId]: freq }` | — | דריסות תדר מקומיות לכל אות-קריאה, נקבעות דרך החוצץ או **📡 Freq table**. המפתחות הם מזהי אות-קריאה באותיות גדולות; הערכים הם מחרוזות MHz מאומתות. מוסר כליל כשהדריסה האחרונה מנוקה. |
| `navaid.overlayBoundsOverrides` | JSON `{ [png]: {sw,ne} \| {tl,tr,bl} }` | — | דריסות גאומטריה לכל תרשים שדה מעורך היישור `?align=1`. ממופתח לפי שם קובץ ה-PNG של השכבה; מיושר-צירים (`sw`/`ne`) או מסובב (`tl`/`tr`/`bl`). גובר על גבולות ה-`airfields.json` עד לאיפוס; מוסר כשהדריסה האחרונה מנוקה. |
| `navaid.plateAirfield` | מחרוזת (ICAO / `auto` / `""`) | `""` | בורר "הצג תרשימים עבור" (*שכבות נוספות → תרשימי שדה*): `""` = כל השדות, `auto` = השדה הראשון והאחרון במסלול, או קוד ICAO בודד. חל על כל חמש שכבות התרשימים. |
| `navaid.ai.provider` | string | `"gemini"` | ספק ה-LLM הפעיל של [עוזר ה-AI](AI-Assistant-he) (`gemini` / `anthropic` / `openrouter` / `deepseek`). |
| `navaid.ai.key.<provider>` | string | — | מפתח ה-API של המשתמש לכל ספק (BYOK). נשלח רק לאותו ספק; לעולם לא לשרת NavAid. |
| `navaid.ai.model.<provider>` | string | לפי ספק | מזהה מודל לכל ספק (ברירות מחדל `gemini-2.5-flash` / `claude-sonnet-5` / `openai/gpt-4o-mini` / `deepseek-chat`). |
| `navaid.ai.baseUrl` | string | — | דריסת כתובת בסיס לספקים תואמי OpenAI (OpenRouter / DeepSeek), למשל פרוקסי CORS. |
| `navaid.ai.panelPos` | JSON `{ x, y }` | — | מיקום החלון של העוזר לאחר גרירה. |
| `navaid.ai.panelSize` | JSON `{ w, h }` | — | גודל החלון של העוזר לאחר שינוי גודל. |

`sessionStorage` (לכל לשונית, מתנקה בסגירת הלשונית):

| מפתח | הערות |
|---|---|
| `navaid.fpOpen` | `"1"` בזמן שמודאל תוכנית הטיסה פתוח — משוחזר בעת החלפת שפה. |
| `navaid.selected` | JSON של הרגל/נקודה/הערה הנבחרת — משוחזר בעת החלפת שפה. |

רשימה זו נורמטיבית נכון ל-`v1.2`.

## קריאה / כתיבה

כל הגישה עוברת דרך עזרים קטנים ב-`core.js` / `ui.js` שתופסים ומתעלמים משגיאות אחסון (גלישה פרטית, חריגת מכסה). מצבי כשל:

- **חריגת מכסה** — NavAid מציג התראה (errStorageFull) כדי שהמשתמש יוכל לייצא את המסלול לפני שימשיך.
- **שגיאת JSON parse או סכמה ב-`navaid.route`** — גרסאות נוכחיות מזהירות ומשמרות את ה-blob השמור המקורי במקום לדרוס אותו במצב ריק.

## סכמת `navaid.route`

```jsonc
{
  "waypoints": [
    {
      "lat": 32.084,
      "lng": 34.778,
      "name": "TLV"          // מחרוזת חובה; השתמשו ב-"" לנקודה ללא שם
    }
  ],
  "legs": [
    {
      "inboundAltitude": 3000,
      "outboundAltitude": 3000,
      "flightSpeed": 90,                // קשר
      "vorRef": "NAT",                  // דריסת VOR אופציונלית לרגל
      "inLabel":  { "a": 0, "p": 44 },  // הסחת סמן: לאורך הרגל & אנכי בפיקסל
      "outLabel": { "a": 0, "p": -44 }
    }
  ],
  "notes": [
    {
      "lat": 32.55,
      "lng": 35.55,
      "text": "climb 4500ft",
      "color": "#ffd84a",
      "shape": "rect"   // או "oval"
    },
    {
      "lat": 32.30,
      "lng": 34.95,
      "text": "Freq change",
      "color": "#ffd84a",
      "shape": "rect",
      "cc": "TYONA",
      "freqName": "PLUTO_WEST",
      "freq": "118.40"
    }
  ]
}
```

`legs.length === max(0, waypoints.length - 1)`.

`inLabel` / `outLabel` הם הסחות סמן שהמרנדרר משתמש בהן. `vorRef` ברגל הוא אופציונלי; כשהוא קיים, הוא דורס את `navaid.vorRef` הגלובלי עבור תאי ה-Radial/DME של אותה רגל בתוכנית הטיסה. קריאות שינוי-תדר נשמרות כהערות כך שייצוא/ייבוא ו-localStorage משמרים את אות-הקריאה, התדר ומיקום זנב הקריאה שהמשתמש בחר. אימות ה-JSON של המסלול הנוכחי קפדני לשדות מוכרים תוך התרת תוספות לתאימות עתידית.

## מפתחות לפי קבוצות

הרשימה נשמרת עדכנית על ידי `tests/settings-sync-allowlist.spec.js`, שנכשל כשהאפליקציה
כותבת מפתח `navaid.*` שאינו מסונכרן ואינו מסומן כמקומי-למכשיר. משפחות עם סיומת מסומנות
ב-`&lt;…&gt;`: `.en` / `.he` למיקומי פאנלים לפי שפה, ו-`.cvfr` / `.lsa` / `.heli` להעדפות
לפי מפה.

| קבוצה | מפתחות |
| --- | --- |
| מתגי תצוגה (`"0"`/`"1"`) | `navaid.showCumTime`, `navaid.showDrift`, `navaid.showMsa`, `navaid.showReporting`, `navaid.showWind`, `navaid.showNotam.&lt;chart&gt;` (+`.last`), `navaid.showLsaBubbles`, `navaid.showCvfr`, `navaid.showHeli`, `navaid.showCircuit`, `navaid.showTraining`, `navaid.showCommfail`, `navaid.limitLegKites`, `navaid.forceSnap` |
| גדלים, עוביים ושקיפויות | `navaid.legLineWidth2` (הסיומת `2` בכוונה — המפתח הוחלף כשטווח המחוון שונה), `navaid.driftLineWidth`, `navaid.legArrowAlpha`, `navaid.cvfrOpacity`, `navaid.heliOpacity`, `navaid.circuitOpacity`, `navaid.trainingOpacity`, `navaid.commfailOpacity`, `navaid.plateOpacity`, `navaid.windFieldOpacity`, `navaid.windFieldAlt` |
| מטוס, תכנית וייצוא | `navaid.defaultSpeed` (מהירות ברירת מחדל מ-מראה/הגדרה), `navaid.profileVS`, `navaid.geTourSpeed`, `navaid.fpColumns`, `navaid.pageSize`, `navaid.vorFreqOverrides`, `navaid.airfieldFreqOverrides` |
| מקור נתונים ותצוגה | `navaid.navDataPrefix`, `navaid.view`, `navaid.routes`, `navaid.tracks.shown` |
| רמזים חד-פעמיים ומצב מקומי | `navaid.hintEmptyRoute`, `navaid.searchTipDone`, `navaid.searchShown`, `navaid.legendPillW`, `navaid.localTiles` |
| סימולטור וכלי פיתוח | `navaid.simOn`, `navaid.simUrl`, `navaid.simFollow`, `navaid.editor.points`, `navaid.editor.polys` |

## איפוס / מיגרציה

למחיקת כל מה ש-NavAid מחזיק:

```js
Object.keys(localStorage)
  .filter(k => k.startsWith('navaid.'))
  .forEach(k => localStorage.removeItem(k));
location.reload();
```

מפתחות שפה-יחידה ישנים (`"Nav"`, `"Heli"`) מומרים לשמות השכבה החדשים בטעינה הראשונה דרך shim מיגרציה קטן ב-`core.js`.

## כללי שמות למפתחות חדשים

- תמיד קידומת `navaid.`.
- אחסנו מחרוזות; סדרו אובייקטים דרך `JSON.stringify`.
- קראו עם `try { … } catch (e) { /* storage unavailable */ }`.
- תעדו את המפתח כאן כשאתם מוסיפים אותו.

</div>
