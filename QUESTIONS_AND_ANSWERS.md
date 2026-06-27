# שאלות, תשובות וקישורי עזרה — SQL Practice

מסמך זה מרכז את **כל 37 השאלות** של האפליקציה, התשובה השמורה לכל שאלה, הטבלאות הרלוונטיות,
מושגי הלימוד (Ideas) המקושרים, וקישורי העזרה.

מקורות הנתונים: `QuestionServer.java` (שאלות + מיפויי טבלאות/מושגים), `AnswerServer.java` (תשובות),
`TutorialServer.java` (מושגים → קישורים).

> מסמך נלווה: [`SPEC.md`](./SPEC.md) — אפיון מלא של האפליקציה.
>
> **אינדקס:** השאלות ממוספרות למשתמש כ‑"Question #1..#37". במערכים בקוד האינדקס מתחיל מ‑0.

---

## מקרא טבלאות

| אינדקס | טבלה | עמודות |
|---|---|---|
| 0 | `SALARIES` | Professor_Name (TEXT), Department (TEXT), Salary (INT) |
| 1 | `CHECKED_OUT` | First_Name (TEXT), Last_Name (TEXT), Book_ID (INT) |
| 2 | `BOOKS` | Book_ID (INT), Book_Name (TEXT), Author (TEXT) |

## מקרא מושגים → קישורי עזרה (Library)

| מושג (Idea) | קישור |
|---|---|
| SELECT Introduction | https://www.w3schools.com/sql/sql_select.asp |
| DISTINCT | https://www.w3schools.com/sql/sql_distinct.asp |
| WHERE | https://www.w3schools.com/sql/sql_where.asp |
| GROUP BY | https://www.w3schools.com/sql/sql_groupby.asp |
| MAX | https://www.w3schools.com/sql/sql_min_max.asp |
| MIN | https://www.w3schools.com/sql/sql_min_max.asp |
| Subqueries | https://www.tutorialspoint.com/sql/sql-sub-queries.htm |
| ORDER BY | https://www.w3schools.com/sql/sql_orderby.asp |
| LIMIT | https://www.tutorialspoint.com/sqlite/sqlite_limit_clause.htm |
| LIKE | http://www.w3schools.com/sql/sql_like.asp |
| Aliases | https://www.w3schools.com/sql/sql_alias.asp |
| INNER JOIN | https://www.w3schools.com/sql/sql_join_inner.asp |
| AVG | https://www.w3schools.com/sql/sql_count_avg_sum.asp |
| SQLite Metadata | https://www.sqlite.org/faq.html#q7 |
| COUNT | https://www.w3schools.com/sql/sql_count_avg_sum.asp |
| AND/OR | https://www.w3schools.com/sql/sql_and_or.asp |
| COALESCE | https://stackoverflow.com/a/6134463 |
| SUM | https://www.w3schools.com/sql/sql_count_avg_sum.asp |
| LEFT JOIN | https://www.w3schools.com/sql/sql_join_left.asp |
| RIGHT JOIN | https://www.w3schools.com/sql/sql_join_right.asp |
| FULL OUTER JOIN | https://www.w3schools.com/sql/sql_join_full.asp |

---

## השאלות

### Question #1
- **שאלה:** Write a query that outputs all of the contents of the table.
- **טבלאות:** `SALARIES`
- **מושגים:** SELECT Introduction
- **תשובה:**
  ```sql
  SELECT * FROM SALARIES;
  ```

### Question #2
- **שאלה:** Write a query that returns the names of all the professors in the table.
- **טבלאות:** `SALARIES`
- **מושגים:** SELECT Introduction
- **תשובה:**
  ```sql
  SELECT Professor_Name FROM SALARIES;
  ```

### Question #3
- **שאלה:** Write a query that returns all departments in the table (no duplicates).
- **טבלאות:** `SALARIES`
- **מושגים:** DISTINCT
- **תשובה:**
  ```sql
  SELECT DISTINCT Department FROM SALARIES;
  ```

### Question #4
- **שאלה:** Write a query that returns the number of professors whose salary is greater than 150000.
- **טבלאות:** `SALARIES`
- **מושגים:** WHERE
- **תשובה:**
  ```sql
  SELECT COUNT(Professor_Name) FROM SALARIES WHERE Salary > 150000;
  ```

### Question #5
- **שאלה:** Write a query that returns all departments and their aggregate salaries (in this column order).
- **טבלאות:** `SALARIES`
- **מושגים:** GROUP BY
- **תשובה:**
  ```sql
  SELECT DEPARTMENT, SUM(Salary) FROM SALARIES GROUP BY DEPARTMENT;
  ```

### Question #6
- **שאלה:** Write a query that returns the name and salary (in this column order) of the professor with the highest salary.
- **טבלאות:** `SALARIES`
- **מושגים:** MAX
- **תשובה:**
  ```sql
  SELECT Professor_Name, MAX(Salary) FROM SALARIES;
  ```

### Question #7
- **שאלה:** Write a query that returns the name and salary (in this column order) of the professor with the highest salary in the "Computer Science" department.
- **טבלאות:** `SALARIES`
- **מושגים:** MAX
- **תשובה:**
  ```sql
  SELECT Professor_Name, MAX(Salary) FROM SALARIES WHERE Department = "Computer Science";
  ```

### Question #8
- **שאלה:** Write a query that returns the name and salaries (in this column order) of the Top 5 highest earning professors.
- **טבלאות:** `SALARIES`
- **מושגים:** ORDER BY, LIMIT
- **תשובה:**
  ```sql
  SELECT Professor_Name, Salary FROM SALARIES ORDER BY Salary DESC LIMIT 5;
  ```

### Question #9
- **שאלה:** Write a query that returns the name and salary (in this column order) of the lowest earning professor.
- **טבלאות:** `SALARIES`
- **מושגים:** MIN
- **תשובה:**
  ```sql
  SELECT Professor_Name, MIN(Salary) FROM SALARIES;
  ```

### Question #10
- **שאלה:** Write a query that returns the department Professor "Zaniolo" works in.
- **טבלאות:** `SALARIES`
- **מושגים:** WHERE
- **תשובה:**
  ```sql
  SELECT Department FROM SALARIES WHERE Professor_Name = "Zaniolo";
  ```

### Question #11
- **שאלה:** Write a query that returns all the professor names that begin with the letter 'C'.
- **טבלאות:** `SALARIES`
- **מושגים:** LIKE
- **תשובה:**
  ```sql
  SELECT Professor_Name FROM SALARIES WHERE Professor_Name LIKE 'C%';
  ```

### Question #12
- **שאלה:** Write a query that returns the third highest salary in the table. Duplicate salaries count as one. For example, if you have 20, 20, 10, and 5, 10 is the second highest salary.
- **טבלאות:** `SALARIES`
- **מושגים:** DISTINCT, ORDER BY, LIMIT
- **תשובה:**
  ```sql
  SELECT DISTINCT Salary FROM SALARIES ORDER BY Salary DESC LIMIT 1 OFFSET 2
  ```

### Question #13
- **שאלה:** Write a query that returns the first and last name (in this column order) of people who share their last name with someone that has also checked out a book.
- **טבלאות:** `CHECKED_OUT`
- **מושגים:** Aliases, Subqueries, AND/OR
- **תשובה:**
  ```sql
  SELECT DISTINCT a.First_Name, a.Last_Name FROM CHECKED_OUT AS a, CHECKED_OUT AS b where a.Last_Name = b.Last_Name AND a.First_Name != b.First_Name
  ```

### Question #14
- **שאלה:** Write a query that returns the first and last name of all people who checked out a book by Terry Crews.
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** INNER JOIN
- **תשובה:**
  ```sql
  SELECT DISTINCT First_Name, Last_Name FROM CHECKED_OUT INNER JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID WHERE Author = "Terry Crews";
  ```

### Question #15
- **שאלה:** Write a query that returns the first and last names of all people who checked out "To Kill a Mockingbird" by Harper Lee.
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** INNER JOIN, AND/OR
- **תשובה:**
  ```sql
  SELECT DISTINCT First_Name, Last_Name FROM CHECKED_OUT INNER JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID WHERE Author = "Harper Lee" AND BOOK_NAME = "To Kill a Mockingbird";
  ```

### Question #16
- **שאלה:** Write a query that returns the average salary of the professors in the table.
- **טבלאות:** `SALARIES`
- **מושגים:** AVG
- **תשובה:**
  ```sql
  SELECT AVG(Salary) FROM SALARIES;
  ```

### Question #17
- **שאלה:** Each professor in the Computer Science department just got a 10,000 dollar raise. Write a query that gives the names and new salaries (in this column order) of the Computer Science professors.
- **טבלאות:** `SALARIES`
- **מושגים:** SELECT Introduction
- **תשובה:**
  ```sql
  SELECT Professor_Name, Salary + 10000 FROM SALARIES WHERE Department = "Computer Science";
  ```

### Question #18
- **שאלה:** Write a query that outputs the SQL statement used to create the above table.
- **טבלאות:** `CHECKED_OUT`
- **מושגים:** SQLite Metadata
- **תשובה:**
  ```sql
  SELECT sql FROM sqlite_master WHERE type = "table" AND tbl_name = "CHECKED_OUT";
  ```

### Question #19
- **שאלה:** Write a query that returns the name and salary (in this column order) of all professors who make more than 4 times as much as the lowest paid professor.
- **טבלאות:** `SALARIES`
- **מושגים:** MIN, Subqueries
- **תשובה:**
  ```sql
  SELECT Professor_Name, Salary FROM SALARIES WHERE Salary > (SELECT MIN(Salary) FROM SALARIES) * 4;
  ```

### Question #20
- **שאלה:** Write a query that returns the number of unique authors who have written books in this table.
- **טבלאות:** `BOOKS`
- **מושגים:** COUNT, DISTINCT
- **תשובה:**
  ```sql
  SELECT COUNT(DISTINCT(AUTHOR)) FROM BOOKS;
  ```

### Question #21
- **שאלה:** Write a query that returns the name and salary (in this column order) of professors who earn between 120000 and 250000 a year (inclusive).
- **טבלאות:** `SALARIES`
- **מושגים:** WHERE, AND/OR
- **תשובה:**
  ```sql
  SELECT Professor_Name, Salary FROM SALARIES WHERE Salary BETWEEN 120000 AND 250000;
  ```

### Question #22
- **שאלה:** Write a query that returns all professors (all columns) who either work in the "Anthropology" department or makes more than 150000 a year.
- **טבלאות:** `SALARIES`
- **מושגים:** WHERE, AND/OR
- **תשובה:**
  ```sql
  SELECT * FROM SALARIES WHERE Department = "Anthropology" OR Salary > 150000;
  ```

### Question #23
- **שאלה:** Write a query that returns the highest salary in the "Computer Science" department.
- **טבלאות:** `SALARIES`
- **מושגים:** MAX
- **תשובה:**
  ```sql
  SELECT MAX(Salary) FROM SALARIES WHERE Department = "Computer Science";
  ```

### Question #24
- **שאלה:** Write a query that returns the number of professors who earn more than twice as much as the lowest paid professor in the "Political Science" department.
- **טבלאות:** `SALARIES`
- **מושגים:** WHERE, Subqueries
- **תשובה:**
  ```sql
  SELECT COUNT(*) FROM SALARIES WHERE Salary > 2 * (SELECT MIN(Salary) FROM SALARIES WHERE Department = "Political Science");
  ```

### Question #25
- **שאלה:** Write a query that returns the names of all books checked out by Justin (first name) Lee (last name).
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** INNER JOIN, AND/OR
- **תשובה:**
  ```sql
  SELECT Book_Name FROM CHECKED_OUT INNER JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID WHERE First_Name = "Justin" AND Last_Name = "Lee";
  ```

### Question #26
- **שאלה:** Write a query that returns the full names (full name is first name followed by a space and then last name) of everyone who has checked out a book. No duplicates!
- **טבלאות:** `CHECKED_OUT`
- **מושגים:** COALESCE, DISTINCT
- **תשובה:**
  ```sql
  SELECT DISTINCT(COALESCE(First_Name, '') || ' ' || COALESCE(Last_Name, '')) AS Name FROM CHECKED_OUT;
  ```

### Question #27
- **שאלה:** Write a query that returns the department that makes the most along with that department's total aggregate salary.
- **טבלאות:** `SALARIES`
- **מושגים:** SUM, GROUP BY
- **תשובה:**
  ```sql
  SELECT Department, SUM(Salary) FROM SALARIES GROUP BY DEPARTMENT ORDER BY SUM(Salary) DESC LIMIT 1;
  ```

### Question #28
- **שאלה:** Write a query that returns the department with the highest average salary along with that average salary.
- **טבלאות:** `SALARIES`
- **מושגים:** AVG, GROUP BY
- **תשובה:**
  ```sql
  SELECT Department, AVG(Salary) FROM SALARIES GROUP BY DEPARTMENT ORDER BY AVG(Salary) DESC LIMIT 1;
  ```

### Question #29
- **שאלה:** Write a query that returns the name, department, and salary (in this column order) of each professor who is the highest earning in their department.
- **טבלאות:** `SALARIES`
- **מושגים:** MAX, GROUP BY
- **תשובה:**
  ```sql
  SELECT Professor_Name, Department, Max(Salary) FROM SALARIES GROUP BY Department;
  ```

### Question #30
- **שאלה:** Write a query that returns the name and salary (in this column order) of each professor who is either a top 3 or bottom 3 earner (include ties).
- **טבלאות:** `SALARIES`
- **מושגים:** DISTINCT, ORDER BY, LIMIT, Subqueries
- **תשובה:**
  ```sql
  SELECT Professor_Name, Salary FROM SALARIES WHERE Salary >= (SELECT DISTINCT Salary FROM SALARIES ORDER BY Salary DESC LIMIT 1 OFFSET 2) OR Salary <= (SELECT DISTINCT Salary FROM SALARIES ORDER BY Salary ASC LIMIT 1 OFFSET 2);
  ```

### Question #31
- **שאלה:** Write a query that returns every department and the number of professors in each one (in this column order).
- **טבלאות:** `SALARIES`
- **מושגים:** GROUP BY, COUNT
- **תשובה:**
  ```sql
  SELECT Department, Count() FROM SALARIES GROUP BY Department;
  ```

### Question #32
- **שאלה:** Write a query that returns the department with the most professors and that number (in this column order).
- **טבלאות:** `SALARIES`
- **מושגים:** GROUP BY, COUNT, ORDER BY, LIMIT
- **תשובה:**
  ```sql
  SELECT Department, Count() FROM SALARIES GROUP BY Department ORDER BY COUNT() DESC LIMIT 1;
  ```

---

## שאלות ה‑JOIN (נוספו בענף `claude/questions-file-location-snab32`)

> ערכים צפויים (מספר שורות בתוצאה) מצוינים לכל שאלה — שימושי לבדיקות.

### Question #33 — LEFT JOIN
- **שאלה:** Using a LEFT JOIN, write a query that returns the first name, last name, and book name (in this column order) for every record in the CHECKED_OUT table. If a checked-out Book_ID has no match in the BOOKS table, the book name should come back empty (NULL).
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** LEFT JOIN
- **תוצאה צפויה:** 13 שורות (כל רשומות ההשאלה; book name = NULL עבור Book_ID 1349 ו‑1234).
- **תשובה שמורה:**
  ```sql
  SELECT First_Name, Last_Name, Book_Name FROM CHECKED_OUT LEFT JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID;
  ```

### Question #34 — LEFT JOIN (Anti-Join)
- **שאלה:** Using a LEFT JOIN, write a query that returns the first and last name (in this column order) of every person whose checked-out Book_ID is missing from the BOOKS table.
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** LEFT JOIN, WHERE
- **תוצאה צפויה:** 2 שורות — Nate Bailey, Soap MacTavish.
- **תשובה שמורה:**
  ```sql
  SELECT First_Name, Last_Name FROM CHECKED_OUT LEFT JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID WHERE BOOKS.Book_ID IS NULL;
  ```

### Question #35 — RIGHT JOIN
- **שאלה:** Write a query that returns the book name and the first name of the person who checked it out (in this column order) for every book in the BOOKS table, including books that were never checked out (first name should be NULL for those). A RIGHT JOIN is the natural tool here; in SQLite you can get the same result with a LEFT JOIN by flipping the table order.
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** RIGHT JOIN
- **תוצאה צפויה:** 20 שורות (11 התאמות, מתוכן Book_ID 2122 פעמיים, + 9 ספרים שלא הושאלו).
- **תשובה שמורה** (ניסוח עמיד לכל גרסת SQLite — LEFT JOIN עם היפוך סדר):
  ```sql
  SELECT Book_Name, First_Name FROM BOOKS LEFT JOIN CHECKED_OUT ON BOOKS.Book_ID = CHECKED_OUT.Book_ID;
  ```
  > הערה: על SQLite מודרני (כולל פורט ה‑Web) ניתן גם: `... FROM CHECKED_OUT RIGHT JOIN BOOKS ON ...`.

### Question #36 — Books Never Checked Out (Right Anti-Join)
- **שאלה:** Write a query that returns the names of all books that have never been checked out (no matching record in the CHECKED_OUT table). Think of it as the unmatched side of a RIGHT/OUTER JOIN between CHECKED_OUT and BOOKS.
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** RIGHT JOIN, WHERE
- **תוצאה צפויה:** 9 שורות (1243, 9240, 9211, 4923, 3923, 5929, 2302, 3824, 8141).
- **תשובה שמורה:**
  ```sql
  SELECT Book_Name FROM BOOKS LEFT JOIN CHECKED_OUT ON BOOKS.Book_ID = CHECKED_OUT.Book_ID WHERE CHECKED_OUT.Book_ID IS NULL;
  ```

### Question #37 — FULL OUTER JOIN
- **שאלה:** Write a query that returns the first name and book name (in this column order) keeping everything from both tables: every checked-out record (even with a missing book) and every book (even if never checked out). This calls for a FULL OUTER JOIN; in SQLite you can emulate one by UNION-ing a LEFT JOIN with its mirror.
- **טבלאות:** `CHECKED_OUT`, `BOOKS`
- **מושגים:** FULL OUTER JOIN
- **תוצאה צפויה:** 22 שורות (13 מצד CHECKED_OUT + 9 ספרים שלא הושאלו).
- **תשובה שמורה** (emulation — עמיד לכל גרסת SQLite, נדרש בגלל SQLite הישן של אנדרואיד):
  ```sql
  SELECT First_Name, Book_Name FROM CHECKED_OUT LEFT JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID
  UNION ALL
  SELECT First_Name, Book_Name FROM BOOKS LEFT JOIN CHECKED_OUT ON BOOKS.Book_ID = CHECKED_OUT.Book_ID WHERE CHECKED_OUT.Book_ID IS NULL;
  ```
  > **בפורט ה‑Web** (SQLite מודרני) ניתן להשתמש בתשובה הפשוטה, שמחזירה בדיוק את אותה קבוצת תוצאות:
  > ```sql
  > SELECT First_Name, Book_Name FROM CHECKED_OUT FULL OUTER JOIN BOOKS ON CHECKED_OUT.Book_ID = BOOKS.Book_ID;
  > ```
  > ה‑emulation נדרש רק כי `FULL OUTER JOIN` נתמך ב‑SQLite רק מגרסה 3.39 (אנדרואיד 14+).

---

## הערות כלליות לפורט

1. **מרכאות בתשובות** — התשובות השמורות משתמשות במרכאות כפולות (`"..."`) ל‑literals של מחרוזת.
   זה עובד ב‑SQLite אך אינו תקני. בפורט הן ימשיכו לעבוד (sql.js מבוסס SQLite), אך אם בונים מחדש
   שאילתות מומלץ להעדיף מרכאות יחיד.
2. **אי‑תלות בסדר** — בדיקת התשובה משווה כקבוצה (ראו `SPEC.md` §4.3), כך שתשובות שקולות מבחינת
   קבוצת התוצאות יתקבלו גם אם נכתבו אחרת.
3. **"in this column order"** — כאשר השאלה מציינת סדר עמודות, יש לשמרו: הבדיקה רגישה לסדר העמודות
   (הוא חלק ממפתח השורה).
