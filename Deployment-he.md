<div dir="rtl">

🇬🇧 [English](Deployment)

# פריסה

NavAid נפרס ל-**GitHub Pages** דרך `.github/workflows/deploy.yml`. אין שלב בנייה — תהליך העבודה מרכיב שתי תיקיות מקור ומעלה אותן כתוצר Pages.

## כתובות

| יעד פריסה | כתובת |
| --- | --- |
| `main` (ייצור) | https://msupino.github.io/NavigationApp/ |
| `dev` (staging) | https://msupino.github.io/NavigationApp/staging/ |
| PR פתוח ‎-> `main` או `dev` | https://msupino.github.io/NavigationApp/pr/NNN/ |
| PR פתוח ‎-> `main` או `dev` | https://msupino.github.io/NavigationApp/branch/BRANCH_NAME/ |

אתר Pages יחיד מארח את כולם. תהליך העבודה מוציא checkout ל-`main` ול-`dev`, ואז סוקר `gh pr list --state open` עבור כל PR שמכוון ל-`main` או `dev`. כל אחד מאורכב ל-`site/pr/NNN/` ו-`site/branch/BRANCH_NAME/`:

```text
main/docs/                       ->  /                     (ייצור)
dev/docs/                        ->  /staging/             (staging)
docs/ של ענף PR                  ->  /pr/NNN/              (תצוגה מקדימה)
docs/ של אותו ענף PR             ->  /branch/BRANCH_NAME/  (תצוגה מקדימה)
```

כך, דחיפה ל-main או ל-dev פורסת מחדש את כל האתר, לוקחת את הענף השני כפי שהוא, בתוספת כל ענפי PR פתוחים.

## ענפים

| ענף | מטרה |
| --- | --- |
| `main` | ייצור. מוגן: נדרש PR, מנהל יכול לעקוף (`enforce_admins: false`). דחיפות כפויות חסומות. מחיקת ענף חסומה. |
| `dev` | Staging. ענף העבודה כברירת מחדל לסוכני AI ולבני אדם. |
| `original-plotter` | ייחוס קפוא של Unity 2019. אל תבצעו commit של שינויי web כאן. |
| `export-leg-attributes` | ענף טיוטת PR ישן. השאירו אותו. |
| `feature/*` | ענפי תכונה מ-`dev` — נפרסים אוטומטית כתצוגת PR כשה-PR פתוח. |

## תהליך עבודה טיפוסי

```text
   feature -> PR -> dev  ->  staging נפרס, אתם בודקים
                    תצוגת PR נפרסת אוטומטית (/pr/NNN/, /branch/BRANCH_NAME/)
                    └─ PR -> main -> ייצור נפרס
```

שורות-פקודה נפוצות (מהרצת שורש המאגר):

```bash
# עדכון dev עם העבודה שלכם, דחיפה, המתנה לפריסת staging
git switch dev
# ...בצעו שינויים, commit...
git push origin dev

# פתיחת PR מ-dev ל-main
gh pr create --base main --head dev --title "<title>" --body "<body>"

# לאחר מיזוג ה-PR, קדמו dev כך שיתאים שוב ל-main
git fetch origin
git switch dev
git merge --ff-only origin/main
git push origin dev
```

## מנגנון Pages פנימי

תרשים של `.github/workflows/deploy.yml`:

1. **משימת Lint** — מריצה `node --check` על כל ה-JS, מאמתת JSON, בודקת עקביות `?v=`. בנייה ופריסה ממשיכות רק אם lint עובר.
2. **משימת Build** (`needs: lint`):
   1. checkout ל-`main` לתוך `m/` ול-`dev` לתוך `d/`, עם Git LFS מופעל.
   2. העתקת `m/docs` ‎-> `site/`, `d/docs` ‎-> `site/staging/`.
   3. סקירת `gh pr list --state open` עבור PRs המכוונים ל-`main` או `dev`. עבור כל אחד, ארכוב ה-`docs/` שלו ל-`site/pr/NNN/` ו-`site/branch/BRANCH_NAME/`, ושכתוב `?v=` ו-`NavAid.version` ל-short SHA של הענף.
   4. העלאת `site` כתוצר Pages.
3. **משימת Deploy** (`needs: build`) — מריצה `actions/deploy-pages@v4`.

`concurrency` משתמש ב-`cancel-in-progress: true` (קבוצה `pages`), כך שדחיפה חדשה מבטלת בנייה שבתהליך ומתחילה מחדש.

### תהליך הסקירה

`.github/workflows/review.yml` מריץ בדיקות מייעצות עמוקות יותר במקביל (ESLint, Semgrep, CodeQL, Lighthouse) בכל דחיפה ל-`main`/`dev` ובכל PR. תוצאותיו מייעצות — הן אינן חוסמות את הפריסה.

## תהליך CI

`.github/workflows/ci.yml` רץ על PRs, דחיפות ל-`main` / `dev`, ו-`workflow_dispatch` ידני. אותן בדיקות lint הן גם חלק מ-`deploy.yml` (שער הבנייה). משימת ה-lint הנוכחית בודקת:

- תחביר JS דרך `node --check` עבור סקריפטי האפליקציה, ה-service worker ומחרוזות השפה.
- JSON parse עבור `docs/manifest.json` ו-`docs/data/nav-waypoints.json`.
- XML parse עבור `docs/sitemap.xml` ו-`docs/BingSiteAuth.xml`.
- תקינות HTML עבור `docs/index.html`, `docs/en/index.html` ו-`docs/he/index.html`.
- עקביות ביטול-מטמון: כל `?v=` ב-`docs/index.html` חייב להתאים.
- שפיות שם מטמון של ה-service worker: `const CACHE = 'navaid-vN';`.

## ביטול מטמון והצגת גרסה

מקור `docs/index.html` שומר מציין משותף כמו `?v=143`; כותבים לא מעלים אותו לכל commit. CI אוכף רק שכל המצייָנים מסכימים. הפריסה משכתבת מצייָנים אלו ל-short SHA של הענף בזמן ההעלאה.

מקור `docs/app/core.js` שומר את גרסת האפליקציה היציבה `1.0`. הפריסה מצרפת את אותו short SHA, כך שמשתמשים רואים ערכים כמו `v1.0-abc1234` בסרגל הכלים. אל תעלו ידנית את גרסת המקור לכל שחרור.

כתובות משיכת מאגר בתוך האפליקציה, כמו `nav-waypoints.json?v=3` ו-`airfields.json?v=1`, נפרדות משכתוב `index.html`. העלו אותן רק כשהמאגר עצמו משתנה.

## מלכודת עקיפת מנהל

דחיפות מנהל שעוקפות הגנת ענף עלולות לעיתים לרשום אירוע עקיפה מבלי להפעיל `CI` או `Deploy`. אם לא מופיעה ריצה בתוך כ-30 שניות לאחר דחיפה, הפעילו ידנית:

```bash
gh workflow run CI --ref dev
gh workflow run Deploy --ref dev
```

העדיפו PRs כשניתן; אירועי pull-request נורים באופן אמין.

## דומיין מותאם אישית

אינו מוגדר נכון לכתיבת שורות אלו. כדי להפעיל:

1. הוסיפו `docs/CNAME` המכיל את הדומיין, למשל `navaid.app`.
2. הגדירו DNS (CNAME / ALIAS) שיצביע ל-`msupino.github.io`.
3. בהגדרות המאגר ‎-> Pages, הגדירו את הדומיין המותאם והפעילו HTTPS.

## SEO / יכולת גילוי

האתר מספק:

- `docs/robots.txt`
- `docs/sitemap.xml` עם הערות hreflang מסוג `xhtml:link`
- `<link rel="canonical">`, `hreflang` (he/en/x-default), ובלוק JSON-LD מסוג `WebApplication` ב-`docs/index.html`
- `docs/BingSiteAuth.xml` לאימות Bing Webmaster Tools

אימות Google Search Console משתמש במאפיין GA4 הקיים; אין צורך בתג מטא נוסף.

## חזרה לאחור (Rollback)

אם פריסת `main` שוברת את הייצור:

1. בצעו revert למיזוג הבעייתי ב-`main` דרך PR.
2. מזגו את ה-PR של ה-revert.
3. Pages נפרס מחדש למצב התקין הקודם.

אם ה-service worker שומר נכס פגום במטמון, העלו את `CACHE = 'navaid-vN'` ב-`docs/sw.js` ופרסו מחדש. תהליך הפריסה מטפל בשכתוב SHA של נכסי `docs/index.html` אוטומטית.

</div>
