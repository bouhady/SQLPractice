# מסמך אפיון — SQL Practice (גרסת Web / React)

מסמך אפיון מלא לפורט של אפליקציית האנדרואיד **SQL Practice PRO** לאפליקציית **Web בריאקט**,
המותאמת לדפדפן **מובייל**. האפיון מבוסס ישירות על קוד הפרויקט המקורי (Java / Android),
ומתאר את כל הלוגיקה, הנתונים, המסכים, מנגנון בדיקת התשובות, ומנגנון ה‑Auto‑Complete במלואו.

> מסמך נלווה: [`QUESTIONS_AND_ANSWERS.md`](./QUESTIONS_AND_ANSWERS.md) — כל השאלות, התשובות וקישורי העזרה.

---

## 1. סקירה כללית

SQL Practice היא אפליקציה ללימוד וכתיבת שאילתות SQL מסוג `SELECT`. היא מספקת:

1. **רשימת שאלות** (37 שאלות) עם מעקב התקדמות.
2. עבור כל שאלה — תיאור הטבלאות הרלוונטיות, ניסוח השאלה, שדה כתיבת שאילתה עם השלמה אוטומטית,
   ובדיקת נכונות מול תשובה שמורה.
3. **Sandbox** — אזור חופשי להרצת כל שאילתת `SELECT` מול בסיס הנתונים.
4. **ספריית לימוד (Library)** — קישורים חיצוניים להסברים על מושגי SQL.
5. מעקב התקדמות מקומי (אילו שאלות נפתרו).

מבחינה ארכיטקטונית האפליקציה **סגורה ואופליין לחלוטין**: הסכימה, הנתונים, השאלות והתשובות
כולם קשיחים בקוד (hard‑coded). בסיס הנתונים הוא SQLite **in‑memory** שנבנה מחדש בכל הפעלה.
זה הופך אותה למועמדת אידיאלית לפורט ל‑Web ללא שרת (client‑side בלבד).

### 1.1 מטרת הפורט

- אפליקציית **React** שרצה כולה בדפדפן (ללא backend).
- **Mobile‑first** — מותאמת לדפדפן נייד (מסך צר, מקלדת מסך, מגע).
- SQLite מקומי בדפדפן באמצעות **WebAssembly** (sql.js / official sqlite‑wasm).
- שמירת התקדמות מקומית (`localStorage`).

---

## 2. Stack טכנולוגי מוצע

| שכבה | בחירה מומלצת | חלופות |
|---|---|---|
| Framework | **React 18** | — |
| Build / Dev | **Vite** | Next.js (אם רוצים SSG/PWA קל) |
| שפה | **TypeScript** | JavaScript |
| מנוע SQLite | **sql.js** (SQLite → WASM, in‑memory) | `@sqlite.org/sqlite-wasm`, `wa-sqlite` |
| עורך SQL | **CodeMirror 6** (`@codemirror/lang-sql`) | Monaco, textarea פשוט + רשימת השלמות |
| ניהול state | React state / Context (האפליקציה קטנה) | Zustand אם נדרש |
| ניתוב | **React Router** | ניווט state‑based פשוט |
| עיצוב | CSS Modules / Tailwind | styled‑components |
| שמירה | `localStorage` | IndexedDB / OPFS (אם רוצים persistence ל‑DB) |

**הערה לגבי גרסת SQLite:** בדפדפן אנו **מקפלים** את גרסת SQLite בעצמנו (חלק מה‑WASM), והיא תמיד עדכנית
(‎3.4x+‎). משמעות מעשית: `FULL OUTER JOIN` ו‑`RIGHT JOIN` **נתמכים במלואם** בפורט ה‑Web — בניגוד
ל‑SQLite המובנה של אנדרואיד הישן (תמיכה רק מ‑SQLite 3.39 / אנדרואיד 14). ראו §9.

---

## 3. מודל הנתונים

בסיס הנתונים מכיל **3 טבלאות** קשיחות. במקור (`SchemaServer.java`, `RowServer.java`) הסכימה
והשורות מוגדרות במערכים; בפורט מומלץ להחזיק אותן כקובצי נתונים (JSON/TS).

### 3.1 סכימה

```
SALARIES     (Professor_Name TEXT, Department TEXT, Salary INT)      — 18 שורות
CHECKED_OUT  (First_Name TEXT,    Last_Name TEXT,  Book_ID INT)     — 13 שורות
BOOKS        (Book_ID INT,        Book_Name TEXT,  Author TEXT)     — 19 שורות
```

קשר לוגי: `CHECKED_OUT.Book_ID = BOOKS.Book_ID` (לא מוגדר כ‑Foreign Key אמיתי).

### 3.2 בניית הטבלאות והזרעת הנתונים (Seeding)

הלוגיקה במקור (`Schema.java`) מייצרת דינמית את משפטי ה‑`CREATE` וה‑`INSERT`:

- **CREATE**: `CREATE TABLE <name>(<col> <type>, ...);`
- **INSERT**: `INSERT INTO <name> (<cols>) VALUES (...);` — כאשר עמודות `TEXT` עטופות במרכאות
  כפולות `"..."` ועמודות `INT` ללא מרכאות.

**נקודות חשובות לפורט:**

1. **מרכאות כפולות למחרוזות** — במקור משתמשים ב‑`"..."`. ב‑SQLite זהו literal מחרוזת (לא תקני אך עובד).
   בפורט מומלץ לעבור ל‑**inserts פרמטריים** (`?`) או למרכאות יחיד `'...'` כדי למנוע באגים
   (למשל בערך `I Don't Read Much`).
2. **`Book_ID` הוא `INT`** — הערך `0022` ב‑CHECKED_OUT וב‑BOOKS יאוחסן כמספר `22` (אפסים מובילים נעלמים).
   יש לשמר התנהגות זו כדי שה‑JOINs יישארו עקביים, או לחלופין לעבור ל‑`TEXT` באופן עקבי (החלטת מוצר).
3. **רענון טבלאות** — במקור (`DataSource.refreshTables`) הטבלאות נבנות מחדש אם מספר השורות בפועל
   שונה מהצפוי. בפורט In‑memory: פשוט בונים הכל מאפס בכל טעינה (`initDb()`), אין צורך בלוגיקת רענון.

> **הנתונים המלאים (כל השורות)** מופיעים בנספח א' של מסמך זה (§13).

---

## 4. לוגיקת ליבה

### 4.1 אתחול בסיס הנתונים

```ts
// pseudo
const db = new SQL.Database();           // in-memory
for (const table of SCHEMAS) {
  db.run(buildCreateStatement(table));   // CREATE TABLE ...
  db.run(buildInsertStatements(table));  // INSERT ... (פרמטרי, מומלץ)
}
```

האתחול קורה **פעם אחת** בטעינת האפליקציה (מקביל ל‑`MySQLiteHelper.onCreate` + `refreshTables`).

### 4.2 הרצת שאילתה (`getResultsOfQuery`)

מקור: `DataSource.getResultsOfQuery`. מחזיר אובייקט `ResultSet { columns, data, exception }`:

- מריץ `rawQuery` על השאילתה.
- שולף שמות עמודות.
- אם 0 שורות → `data = []` (מערך ריק, לא null).
- אחרת בונה `String[][]` כאשר כל תא מומר ל‑String לפי **טיפוס** העמודה:
  - `STRING` → הערך כמחרוזת
  - `INTEGER` → `String.valueOf(int)`
  - `FLOAT` → `String.valueOf(float)`
  - `NULL` → `null` (יוצג בהמשך כמחרוזת `"null"`)
- אם נזרקת שגיאת SQL → מחזיר `ResultSet(null, null, errorMessage)`.

**קוויארק לשימור בפורט:** טיפוס כל עמודה נקבע לפי **השורה הראשונה בלבד** של התוצאה
(`typeDict` נדגם מהשורה הראשונה). אם בשורה הראשונה הערך הוא `NULL`, כל העמודה תיקרא כ‑`NULL`.
בפורט מומלץ לקבוע טיפוס לכל תא בנפרד (sql.js מחזיר ערכים מוקלדים), אך יש לוודא שייצוג המחרוזת
זהה לזה של התשובה השמורה (ראו 4.3) — אחרת ההשוואה תיכשל.

**ייצוג ערכים כמחרוזת — קריטי לבדיקה:**
- `NULL` → `"null"`
- מספר שלם → ללא נקודה עשרונית (`150000`)
- מספר עשרוני → ייצוג ברירת המחדל של float

יש להגדיר פונקציית `cellToString(value)` אחת ולהשתמש בה גם להצגה וגם להשוואה.

### 4.3 בדיקת התשובה (`AnswerChecker`) — האלגוריתם המדויק

זהו לב האפליקציה. מקור: `AnswerChecker.checkAnswer(questionNumber, userQuery)`.

```
1. userResult     = run(userQuery)
2. correctResult  = run(storedAnswer[questionNumber])
3. wasCorrect = true
4. אם userResult ריק/שגוי (null או 0 שורות) → wasCorrect = false
5. אחרת:
   a. בונים Set מכל שורות המשתמש, כאשר כל שורה מקודדת כך:
        rowKey = "~~|}" + col0 + "~~|}" + col1 + "~~|}" + ... + "~~|}"
      (מפריד "~~|}" בתחילת השורה ואחרי כל תא)
   b. אם userResult.length != correctResult.length → wasCorrect = false
   c. לכל שורה בתשובה הנכונה, אם rowKey שלה לא נמצא ב‑Set של המשתמש → wasCorrect = false
6. מחזיר ResponseBundle { wasCorrect, userResult, correctResult }
```

**מאפיינים חשובים של האלגוריתם (יש לשמר במדויק):**

1. **השוואה כקבוצה (Set), אי‑תלות בסדר** — סדר השורות לא משנה. לכן אין צורך ב‑`ORDER BY`
   בתשובת המשתמש (אלא אם השאלה דורשת זאת לוגית, אבל הבדיקה עצמה לא רגישה לסדר).
2. **שוויון אורך + הכלה** — הבדיקה היא: `length(user) == length(correct)` **וגם** כל שורה
   בתשובה הנכונה מופיעה בקבוצת המשתמש. היא **לא** בודקת שכל שורה של המשתמש קיימת בתשובה הנכונה
   (ההגנה מכך היא רק שוויון האורך).
3. **קידוד שורה כולל את כל העמודות** עם המפריד `~~|}`. מספר העמודות וסדרן בתוך השורה משפיע
   (כי הוא חלק ממחרוזת המפתח). שני result sets עם אותם ערכים אך סדר עמודות שונה — **לא** יותאמו.
   לכן ניסוח השאלות מציין לעיתים "in this column order".
4. **טיפול ב‑NULL** — `NULL` הופך ל‑`"null"` בשני הצדדים (אותו מסלול המרה), כך שהם מתאזנים.
   חובה שייצוג ה‑NULL יהיה זהה בשני הצדדים.

**מימוש מומלץ בפורט (TypeScript):**

```ts
function rowKey(row: (string | null)[]): string {
  return "~~|}" + row.map(cellToString).join("~~|}") + "~~|}";
}

function checkAnswer(qIndex: number, userSql: string): ResponseBundle {
  const user = runQuery(userSql);
  const correct = runQuery(ANSWERS[qIndex]);

  let ok = true;
  if (!user.data || user.data.length === 0) {
    ok = false;
  } else {
    const userKeys = new Set(user.data.map(rowKey));
    if (user.data.length !== correct.data.length) ok = false;
    for (const r of correct.data) if (!userKeys.has(rowKey(r))) ok = false;
  }
  return { wasCorrect: ok, user, correct };
}
```

> שימו לב: התשובות השמורות חייבות לרוץ בהצלחה במנוע ה‑SQLite שבחרתם. בפורט ה‑Web (SQLite מודרני)
> ניתן להחליף את תשובת שאלה 37 מ‑emulation מבוסס `UNION ALL` לפתרון פשוט `FULL OUTER JOIN`
> (ראו §9 והערה במסמך ה‑Q&A).

### 4.4 קישור שאלה ↔ טבלאות ↔ מושגים

לכל שאלה במקור שלושה מערכים מקבילים (אינדקס משותף):

- `questions[i]` — טקסט השאלה.
- `questionTablePairings[i]` — מערך אינדקסים של הטבלאות הרלוונטיות (0=SALARIES, 1=CHECKED_OUT, 2=BOOKS).
  משמש להצגת תיאורי הטבלאות הרלוונטיות **ולצמצום מקורות ה‑Auto‑Complete** לשאלה זו.
- `questionIdeaPairings[i]` — מערך מושגי לימוד (Ideas) המקושרים לשאלה; כל מושג ממופה ל‑URL עזרה.

בפורט מומלץ מבנה נתונים אחד:

```ts
interface QuestionDef {
  text: string;
  tables: number[];     // אינדקסי טבלאות
  ideas: string[];      // מפתחות מושגים (ראו IDEA_URLS)
  answer: string;       // שאילתת התשובה השמורה
}
```

### 4.5 מעקב התקדמות, "פעם ראשונה" ודירוג

מקור: `PreferencesManager` (SharedPreferences). בפורט → `localStorage`:

| מקור (key) | משמעות | מימוש Web |
|---|---|---|
| `completedQuestions` (Set<String>) | אינדקסי שאלות שנפתרו נכון | `localStorage` JSON array/set |
| `firstTime` (bool) | האם זו פתיחה ראשונה (להצגת דיאלוג ברוכים הבאים) | `localStorage` flag |
| `numAppOpens` (int) | מונה פתיחות; בפתיחה ה‑5 מוצג דיאלוג "דרג אותנו" | אופציונלי; ראו §9 — בדפדפן אין Play Store |

- שאלה מסומנת כ‑"הושלמה" כאשר `wasCorrect == true` (ב‑`displayResponse`).
- ברשימת השאלות מוצג אייקון ✔ ירוק (הושלמה) או ✘ אדום (לא הושלמה).

### 4.6 שאלה אקראית

מקור: `Utils.getRandomQuestionIndex(current)` — בוחר אינדקס אקראי **שונה** מהשאלה הנוכחית
(מערבב את כל האינדקסים פרט לנוכחי ומחזיר את הראשון). בפורט: זהה.

---

## 5. מנגנון ה‑Auto‑Complete — אפיון מלא

מקור: `QueryAutocompleteAdapter.java`. זהו רכיב מרכזי בחוויית המשתמש — השלמה אוטומטית "חכמה"
לשדה כתיבת השאילתה. להלן אפיון מלא לשחזור מדויק בפורט ה‑Web.

### 5.1 מקורות ההצעות (Suggestion Sources)

קבוצת ההצעות (`itemsAll`, ללא כפילויות) מורכבת מ‑4 מקורות:

1. **מילות מפתח קבועות של SQL** (`CONSTANTS`) — רשימה קשיחה:
   ```
   SELECT, FROM, WHERE, COUNT, ORDER BY, GROUP BY, MAX, MIN, DISTINCT, DESC, ASC,
   LIMIT, AND, OR, AS, SUM, LIKE, INNER JOIN, LEFT JOIN, RIGHT JOIN, OUTER JOIN, AVG,
   sql, sqlite_master, tbl_name, type, table, BETWEEN, COALESCE, OFFSET
   ```
   (כולל מטא‑דאטה של SQLite: `sqlite_master`, `tbl_name`, `sql`, `type` — לשאלת המטא‑דאטה.)

2. **שמות הטבלאות** הרלוונטיות (`schema.getName()`).

3. **שמות העמודות** של אותן טבלאות (`column.getRowName()`).

4. **ערכי התאים (Cell values)** — כל הערכים הייחודיים מכל השורות של הטבלאות הרלוונטיות
   (`Schema.createSuggestions()` → אוסף ייחודי של כל ערכי השורות). כך, למשל, שמות פרופסורים,
   מחלקות, שמות ספרים ומחברים מוצעים אוטומטית.

> **תחימה לפי הקשר (Scoping):**
> - ב‑**מסך שאלה** (`QuestionFragment`) — ה‑Auto‑Complete מקבל רק את הטבלאות **הרלוונטיות לשאלה**
>   (`serveSomeTables(relevantTables)`). כלומר שמות עמודות/ערכים מטבלאות לא רלוונטיות לא יוצעו.
> - ב‑**Sandbox** (`SandboxActivity`) — מקבל את **כל** הטבלאות (`serveAllTables()`).

### 5.2 לוגיקת הסינון (Filtering)

מתבצעת על הטקסט המלא של השדה בכל הקלדה. מקור: `nameFilter.performFiltering`.

**שלב א' — חילוץ "מילת המטרה" (target token):**
1. מפצלים את כל הטקסט לפי **רווח** (`" "`); לוקחים את **האסימון האחרון**.
2. מפצלים את האסימון לפי `"("`; לוקחים את החלק האחרון. (כדי לתמוך ב‑`COUNT(Prof...`.)
3. מפצלים לפי `"` (מרכאות כפולות); לוקחים את החלק האחרון. (כדי לתמוך בערכים במרכאות.)
4. התוצאה היא ה‑`target` — הקידומת שלפיה מחפשים.

**שלב ב' — מיון/בחירת הצעות:**
- אם `target` ריק (אחרי trim) → אין הצעות.
- אחרת, עוברים על כל פריט ב‑`itemsAll` ומוסיפים אם:
  - `item.toLowerCase().startsWith(target.toLowerCase())` (התחלה תואמת, **case‑insensitive**), **וגם**
  - `!item.equalsIgnoreCase(target)` (לא להציע פריט שכבר הוקלד במלואו).
- **תקרה של 10 הצעות** — עוצרים בהגעה ל‑10.

**שלב ג' — פרסום (publishResults):** אם יש לפחות תוצאה אחת — מנקים את הרשימה ומציבים את ההצעות החדשות.

### 5.3 התנהגות בעת בחירת הצעה (On‑Select / Replacement)

מקור: `setUpAC` (OnItemClickListener) + מעקב `currentInput` (ב‑`beforeTextChanged`).

כאשר המשתמש בוחר הצעה, יש לשמר את **הקידומת** של האסימון הנוכחי (סוגריים/מרכאות) ולהחליף רק את החלק שאחריהם:

1. מפצלים את הטקסט הנוכחי לפי רווח → `pieces`. האסימון האחרון הוא היעד.
2. בונים `autoFill`:
   - אם האסימון האחרון מכיל `"("` → משמרים `prefix + "("` (למשל `COUNT(`).
   - אחרת אם מכיל `"` → משמרים `prefix + "` (פתיחת מרכאה).
3. מוסיפים את טקסט ההצעה שנבחרה ל‑`autoFill`.
4. מחליפים את האסימון האחרון ב‑`autoFill`, מחברים את כל האסימונים חזרה עם רווחים, ומוסיפים רווח בסוף.
5. מציבים את הטקסט בשדה וממקמים את הסמן בסוף (`setSelection(length)`).

**דוגמאות:**
| טקסט נוכחי | בחירה | תוצאה |
|---|---|---|
| `SELECT Prof` | `Professor_Name` | `SELECT Professor_Name ` |
| `SELECT COUNT(Sal` | `Salary` | `SELECT COUNT(Salary ` |
| `... WHERE Department = "Comp` | `Computer Science` | `... WHERE Department = "Computer Science ` |

> שימו לב: המנגנון המקורי **לא** סוגר אוטומטית סוגריים/מרכאות — הוא רק משמר את מה שכבר נפתח.

### 5.4 רכיב תצוגה (Dropdown)

- כל פריט מוצג ב‑layout פשוט (`acquery_item.xml` → `TextView` בודד בשם `suggestion`).
- בפורט: רש"ת dropdown מתחת לעורך, פריט = טקסט ההצעה, לחיץ/נגיש למגע.

### 5.5 מימוש מומלץ בפורט

- אם משתמשים ב‑**CodeMirror 6** עם `@codemirror/autocomplete`: לממש `CompletionSource` שמחזיר
  את ההצעות לפי אותה לוגיקת tokenization (אפשר להשתמש ב‑`completeFromList` בשילוב חישוב target ידני,
  או ב‑regex של `matchBefore`). יש לשמר: 4 המקורות, ה‑scoping לפי שאלה, case‑insensitive, תקרת 10,
  ושימור prefix של `(`/`"`.
- חלופה פשוטה: `<input>`/`<textarea>` + רשימת dropdown מותאמת אישית המיישמת בדיוק את §5.2–§5.3.

---

## 6. מסכים וזרימת ניווט

| # | מסך (Android) | תיאור | רכיב React מקביל (מוצע) |
|---|---|---|---|
| 0 | **Splash** | מסך פתיחה, ניתוב מיידי ל‑Main | אין צורך (או splash קצר) |
| 1 | **Main / Question List** | רשימת 37 שאלות עם אייקון השלמה (✔/✘) ותגיות מושגים; תפריט: Library, Settings, Sandbox | `<QuestionList/>` |
| 2 | **Question** (ViewPager) | דפדוף בין שאלות (swipe). מציג: תיאור טבלאות, ניסוח, שדה שאילתה + Auto‑Complete, "Execute Query", "View Our Answer". תפריט: שאלה אקראית, חומרי לימוד | `<QuestionPager/>` / route `/question/:id` |
| 3 | **Answer Checker** | תוצאת בדיקה: פסק דין (נכון/שגוי), טבלת תוצאות המשתמש, טבלת התשובה הנכונה, כפתורים: Retry / Next / View Answer | `<AnswerResult/>` |
| 4 | **Sandbox** | הרצת כל שאילתת SELECT מול כל הטבלאות; Auto‑Complete על כל הטבלאות | `<Sandbox/>` |
| 5 | **Sandbox Result** | מציג את השאילתה ואת טבלת התוצאות (או הודעת ריק) | `<SandboxResult/>` |
| 6 | **Settings** | רשימה: Send feedback, My other apps, Rate this app, Source code, Database tables | `<Settings/>` |
| 7 | **Database Tables** | תיאור כל הטבלאות (שמות + עמודות + טיפוסים) | `<DatabaseTables/>` |
| 8 | **Web / Help** | WebView לקישור עזרה של מושג | קישור חיצוני / טאב חדש |

### 6.1 זרימות מרכזיות

```
Splash → Main
Main → (לחיצה על שאלה) → Question[#] → (Execute) → Answer Checker
                                   ↘ (Next Question מחזיר RESULT_OK) → Question[#+1]
                                   ↘ (Retry) → חזרה לאותה שאלה
Main → (תפריט) → Settings / Sandbox / Library(dialog)
Sandbox → (Execute) → Sandbox Result
Settings → Database Tables
כל מסך עם "View Our Answer"/Library → Web/Help (קישור חיצוני)
```

### 6.2 פרטי התנהגות לשימור

- **בדיקת תקינות לפני מעבר**: בלחיצת Execute, השאילתה מורצת תחילה ל‑validation. אם היא **לא חוקית**
  (זרקה שגיאה, `data == null`) — מוצג Snackbar עם הודעת שגיאה (`invalid_select` עם פירוט השגיאה),
  ולא עוברים מסך. רק אם תקינה — עוברים למסך התוצאה.
- **מסך Answer Checker** מציג:
  - אם תקין אך השאילתה החזירה `null` → "Your query was not valid."
  - אם `data.length == 0` → "Your query did not return anything."
  - אחרת → טבלת התוצאות של המשתמש + טבלת התשובה הנכונה (שורה ראשונה = כותרות מודגשות).
  - "Next Question" מוצג רק אם נכון **ולא** השאלה האחרונה.
  - "Retry" מוצג אם שגוי.
- **דיאלוג "View Our Answer"** — מציג את שאילתת התשובה השמורה עם כפתור "Copy answer" (העתקה ל‑clipboard).
- **דפדוף בשאלות** (ViewPager) — בפורט: swipe/החלקה או חיצים; הכותרת מציגה "Question #N".

---

## 7. UI / עיצוב

### 7.1 פלטת צבעים (מקור `colors.xml`)

| שם | ערך | שימוש |
|---|---|---|
| app_turquoise | `#009688` | צבע ראשי (action bar, snackbar, כפתורים) |
| dark_teal | `#00796B` | גוון כהה משלים |
| white | `#FFFFFF` | רקע |
| red | `#E50000` | אייקון "לא הושלם" ✘ |
| green | `#009900` | אייקון "הושלם" ✔ |
| dark_gray | `#696969` | טקסט משני |
| header_black | `#DE000000` | כותרות |
| background_light_gray | `#F5F5F5` | רקע משני |

### 7.2 רכיבים ומיפוי

| מקור (Android) | מקביל Web מוצע |
|---|---|
| `MaterialDialog` (welcome / rate / answer / library) | Modal/Dialog נגיש |
| `Snackbar` (שגיאות, אישור העתקה) | Toast/Snackbar בתחתית המסך |
| `rounded_button` (Execute / View Answer) | כפתור ראשי מעוגל, מלוא הרוחב |
| `TableLayout` (תוצאות) | טבלת HTML עם גלילה אופקית במובייל |
| `AutoCompleteTextView` | עורך SQL + dropdown השלמות (§5) |
| Iconify (Ionicons/FontAwesome) | ספריית אייקונים (lucide / react-icons) |

---

## 8. דרישות התאמה לדפדפן מובייל (Mobile‑First)

1. **Viewport רספונסיבי** — `<meta name="viewport" content="width=device-width, initial-scale=1">`,
   עמודה אחת, רוחב מלא.
2. **יעדי מגע** — כפתורים ופריטי רשימה ≥ 44px גובה.
3. **מקלדת מסך** — שדה השאילתה לא יוסתר ע"י המקלדת; גלילה אוטומטית לשדה הפעיל. שקול `inputmode`
   ו‑`autocapitalize="off"`, `autocorrect="off"`, `spellcheck="false"` בעורך ה‑SQL.
4. **טבלאות תוצאה רחבות** — עטיפה ב‑container עם `overflow-x: auto` (גלילה אופקית) כי תוצאות
   עלולות להיות רחבות מהמסך.
5. **dropdown ההשלמות** — ממוקם צמוד לעורך, גובה מוגבל עם גלילה, נגיש למגע, לא חורג מהמסך.
6. **ביצועים** — טעינת ה‑WASM (~1MB) פעם אחת; הצגת מצב טעינה ראשוני. אתחול ה‑DB מהיר (נתונים קטנים).
7. **PWA (אופציונלי)** — Manifest + Service Worker לקאשינג של ה‑WASM והנכסים → שימוש אופליין מלא,
   "הוסף למסך הבית". מתאים מאוד לאופי האופליין של האפליקציה.
8. **נגישות** — ניגודיות, תוויות `aria`, ניווט מקלדת.

---

## 9. הבדלים והתאמות מול גרסת האנדרואיד

| נושא | אנדרואיד (מקור) | פורט Web |
|---|---|---|
| מנוע SQLite | SQLite **מערכתי** של המכשיר (גרסה תלוית‑אנדרואיד) | SQLite **מקופל** (WASM), גרסה מודרנית קבועה |
| `FULL OUTER JOIN` / `RIGHT JOIN` | נתמך רק מ‑SQLite 3.39 (אנדרואיד 14+) → בשאלה 37 נדרש emulation עם `UNION ALL` | **נתמך תמיד** → ניתן להשתמש בתשובה הפשוטה `FULL OUTER JOIN` |
| שמירת מצב | SharedPreferences | `localStorage` (ואופציונלי IndexedDB/OPFS ל‑DB) |
| WebView לעזרה | מסך WebView פנימי | קישור חיצוני / טאב חדש / iframe |
| "Rate this app" / Play Store | פתיחת Play Store | להסיר, או להחליף בקישור/שיתוף. דיאלוג הדירוג בפתיחה ה‑5 — אופציונלי |
| "My other apps" / "Source code" / "Send feedback" | Intents (mailto, Play, GitHub) | קישורים רגילים (`mailto:`, URL) |
| בניית טבלאות מחדש | לוגיקת `refreshTables` לפי ספירת שורות | בנייה מאפס בכל טעינה (in‑memory) |

> **המלצה לשאלה 37:** בפורט ה‑Web ניתן (ורצוי) לפשט את התשובה השמורה ל:
> `SELECT First_Name, Book_Name FROM CHECKED_OUT FULL OUTER JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID;`
> כיוון ש‑SQLite ב‑WASM תומך בכך. ה‑emulation מבוסס `UNION ALL` נדרש רק בגלל SQLite הישן של אנדרואיד.

---

## 10. מבנה פרויקט מוצע

```
sqlpractice-web/
├─ public/
│  └─ sql-wasm.wasm                 # קובץ ה-WASM של sql.js
├─ src/
│  ├─ data/
│  │  ├─ schema.ts                  # 3 הטבלאות: שמות, עמודות, טיפוסים
│  │  ├─ rows.ts                    # כל שורות הנתונים (seed)
│  │  ├─ questions.ts               # 37 שאלות: text, tables, ideas, answer
│  │  └─ ideas.ts                   # מיפוי מושג → URL עזרה
│  ├─ db/
│  │  ├─ initDb.ts                  # אתחול sql.js + CREATE/INSERT
│  │  ├─ runQuery.ts                # getResultsOfQuery + cellToString
│  │  └─ checkAnswer.ts             # אלגוריתם הבדיקה (§4.3)
│  ├─ autocomplete/
│  │  └─ sqlCompletion.ts           # מנגנון ה-Auto-Complete (§5)
│  ├─ progress/
│  │  └─ progress.ts                # localStorage: completed/firstTime
│  ├─ components/
│  │  ├─ QuestionList.tsx
│  │  ├─ QuestionPager.tsx
│  │  ├─ SqlEditor.tsx              # עורך + השלמות
│  │  ├─ ResultTable.tsx
│  │  ├─ AnswerResult.tsx
│  │  ├─ Sandbox.tsx
│  │  ├─ SandboxResult.tsx
│  │  ├─ Settings.tsx
│  │  └─ DatabaseTables.tsx
│  ├─ App.tsx
│  └─ main.tsx
└─ index.html
```

---

## 11. פירוק רכיבי React (תמצית)

- **`<QuestionList>`** — קורא `questions` + מצב התקדמות; פריט = מספר שאלה, תגיות מושגים, אייקון ✔/✘;
  קליק → ניווט לשאלה.
- **`<QuestionPager>`** — מחזיק את האינדקס הנוכחי; מציג `<SqlEditor>` עם scope של טבלאות השאלה;
  כפתורי Execute / View Answer; תפריט: Random / Materials (קישורי מושגים).
- **`<SqlEditor>`** — עורך טקסט + מנגנון ההשלמה (§5), מקבל `tables` (scope).
- **`<ResultTable>`** — מקבל `{columns, data}`; שורת כותרות מודגשת; גלילה אופקית.
- **`<AnswerResult>`** — מריץ `checkAnswer`; מציג פסק דין + שתי טבלאות + כפתורי Retry/Next/View Answer;
  בהצלחה מסמן את השאלה כהושלמה.
- **`<Sandbox>` / `<SandboxResult>`** — הרצה חופשית מול כל הטבלאות.
- **`<Settings>` / `<DatabaseTables>`** — סטטיים ברובם.

---

## 12. בדיקות (Testing)

1. **תקינות הזרעת הנתונים** — וידוא 18/13/19 שורות בטבלאות; וידוא ש‑`Book_ID 0022` → `22`.
2. **אלגוריתם הבדיקה** — בדיקות יחידה ל‑`checkAnswer`: סדר שורות שונה עדיין נכון; מספר עמודות/סדר
   שגוי → לא נכון; טיפול ב‑NULL (`"null"`); תשובה ריקה/שגויה → לא נכון.
3. **התאמת כל 37 התשובות** — להריץ כל `answer` שמורה ולוודא שהיא רצה ללא שגיאה ושהמנגנון מחזיר
   `wasCorrect == true` כשמזינים אותה כקלט משתמש.
4. **שאלות ה‑JOIN (32–37)** — לוודא ספירות תוצאה (ראו ערכים צפויים במסמך ה‑Q&A): 13 / 2 / 20 / 9 / 22.
5. **Auto‑Complete** — בדיקות ל‑tokenization (רווח/סוגריים/מרכאות), case‑insensitivity, תקרת 10,
   scoping לפי שאלה, ושימור prefix בבחירה.
6. **רספונסיביות מובייל** — בדיקה על רוחבי מסך נפוצים; גלילת טבלה רחבה; התנהגות מקלדת מסך.

---

## 13. נספח א' — הנתונים המלאים (Seed Data)

### SALARIES `(Professor_Name TEXT, Department TEXT, Salary INT)`

| Professor_Name | Department | Salary |
|---|---|---|
| Zaniolo | Computer Science | 130000 |
| Eggert | Computer Science | 170000 |
| Cho | Computer Science | 150000 |
| Fowler | Anthropology | 80000 |
| Wertheim | Anthropology | 95000 |
| Yang | Anthropology | 120000 |
| Kreger | Political Science | 190000 |
| Saverin | Political Science | 90000 |
| Chen | Electrical Engineering | 125000 |
| White | Management | 150000 |
| Calderon | Journalism | 200000 |
| Lee | Computer Science | 250000 |
| Jacob | Biology | 175000 |
| Ng | Sociology | 50000 |
| Hsieh | Chemical Engineering | 400000 |
| Muniain | Spanish | 160000 |
| Guerin | Management | 500000 |
| John | Economics | 250000 |

### CHECKED_OUT `(First_Name TEXT, Last_Name TEXT, Book_ID INT)`

| First_Name | Last_Name | Book_ID |
|---|---|---|
| Alex | Chiou | 9024 |
| Justin | Lee | 3492 |
| Justin | Lee | 2122 |
| Justin | Lee | 9001 |
| Tyrell | Lee | 0022 → 22 |
| Raymond | Chen | 3999 |
| Phil | Chen | 8743 |
| Nate | Bailey | 1349 |
| Nate | Bailey | 3422 |
| Derek | Ng | 3242 |
| John | Smith | 2394 |
| Soap | MacTavish | 1234 |
| John | Cena | 2122 |

### BOOKS `(Book_ID INT, Book_Name TEXT, Author TEXT)`

| Book_ID | Book_Name | Author |
|---|---|---|
| 9024 | Acting for Dummies | Nicolas Cage |
| 3492 | Euro Training for Dummies | Terry Crews |
| 2122 | To Kill a Mockingbird | Harper Lee |
| 9001 | Achieving Super Saiyan | Terry Crews |
| 0022 → 22 | How to be a Charger | Terry Crews |
| 3999 | The Art of Learning | Josh Waitzkin |
| 8743 | How to be a Sweet Cop | Terry Crews |
| 3422 | IEOR - Master Level | John Buckingham |
| 3242 | 42 Wonderful Spaghetti Recipes | Merm |
| 2394 | Game of Thrones: Book 1 | George R.R. Martin |
| 1243 | Pro Sniping 3 | Tony Kampy |
| 9240 | War and Peace | Some Dude |
| 9211 | 1984 | George Orwell |
| 4923 | Animal Farm | George Orwell |
| 3923 | Jane Eyre | Jane Smith |
| 5929 | Invisible Man | Barack Obama |
| 2302 | Memories from the Navy Feel Team | Sergeant McFeelz |
| 3824 | Going HAM for Derps | A Cool Dude |
| 8141 | I Don't Read Much | Developer of this App |

**שורות "יתומות" (חשובות לשאלות OUTER JOIN):**
- ב‑CHECKED_OUT עם `Book_ID` שאין לו התאמה ב‑BOOKS: `1349` (Nate Bailey), `1234` (Soap MacTavish).
- ב‑BOOKS שמעולם לא הושאלו (9 ספרים): 1243, 9240, 9211, 4923, 3923, 5929, 2302, 3824, 8141.

---

*נכתב על בסיס קוד המקור של `bouhady/SQLPractice` (חבילת `randomappsinc.com.sqlpractice`).*
