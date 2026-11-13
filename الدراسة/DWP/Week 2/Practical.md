# Week 2 | ملخص العملي

## ١. أنشئ الجداول وأضف البيانات

افتح Instate واختر **PostgreSQL**. نفّذ المثال بالترتيب في مساحة تجريبية جديدة. أنشئ نوع الحالة وجدول الأقسام أولًا، ثم أنشئ جدول الطلاب.

```sql
CREATE TYPE student_status AS ENUM ('ACTIVE', 'INACTIVE');

CREATE TABLE department (
  department_id INTEGER PRIMARY KEY,
  department_name TEXT NOT NULL
);

CREATE TABLE student (
  student_id INTEGER PRIMARY KEY,
  student_name TEXT NOT NULL,
  email TEXT UNIQUE,
  age INTEGER NOT NULL CHECK (age >= 18),
  status student_status NOT NULL DEFAULT 'ACTIVE',
  department_id INTEGER NOT NULL REFERENCES department(department_id)
);

INSERT INTO department (department_id, department_name)
VALUES (1, 'IT');

INSERT INTO student (student_id, student_name, email, age, department_id)
VALUES (1, 'Ali', 'ali@example.com', 21, 1),
       (2, 'Sara', NULL, 22, 1);
```

- `PRIMARY KEY` يميّز كل صف، و`REFERENCES` يشترط وجود القسم. يمكن لطالبين استخدام نفس رقم القسم.
- `CHECK (age >= 18)` يشترط عمرًا لا يقل عن ١٨، و`NOT NULL` يجعل العمر إلزاميًا. `UNIQUE` يمنع تكرار الإيميلات الموجودة ويسمح هنا بإيميل مفقود.
- تركنا `status` خارج قائمة الإدخال، فحصل الطالبان على القيمة الافتراضية `ACTIVE`. نكتب النص باقتباس مفرد مثل `'Sara'`، ونكتب `NULL` دون اقتباس.

## ٢. اعرض الصفوف وعدّلها واحذفها

```sql
SELECT student_name
FROM student
WHERE email IS NULL;

UPDATE student
SET email = 'sara@example.com'
WHERE student_id = 2;

DELETE FROM student
WHERE student_id = 1;

SELECT * FROM student;
```

الاستعلام الأول يعرض **Sara**. يعدّل `UPDATE` إيميلها فقط، ويحذف `DELETE` صف علي فقط. آخر استعلام يعرض **Sara** بإيميلها الجديد وحالة `ACTIVE`. بدون `WHERE`، يطبّق `UPDATE` أو `DELETE` على كل الصفوف.

### أوامر إضافية من المحاضرة

- `DATE '2026-11-13'` مثال على كتابة تاريخ، و`CURRENT_DATE` يعطي تاريخ اليوم.
- في عميل `psql`، يعرض `\du` الأدوار، ويبدّل `\c` الاتصال بقاعدة بيانات. يستخدم مسؤول القاعدة `GRANT SELECT` لمنح القراءة و`REVOKE SELECT` لسحب ذلك المنح.
- في التطبيق، استخدم استعلامًا بمعامل مثل `WHERE student_name = $1` ومرّر الاسم كقيمة منفصلة.

---

# Week 2 | Practical summary

## 1. Create tables and insert data

Choose **PostgreSQL** in Instate and run the first block above in a fresh practice workspace. Create the enum and department table before the student table. Insert the department before the students that reference it.

- `PRIMARY KEY` identifies each row. `REFERENCES` requires an existing department. Several students can share the same department ID.
- `CHECK (age >= 18)` sets the minimum age. `NOT NULL` makes age mandatory. `UNIQUE` prevents duplicate email values and allows a missing email in this example.
- Both students default to `ACTIVE` because the insert omits `status`. Use single quotes for strings such as `'Sara'`, and write `NULL` without quotes.

## 2. Read, update and delete rows

Run the second block above. The first query returns **Sara** because her email is missing. The update adds her email, and the delete removes Ali. The final query returns **Sara** with her new email and status `ACTIVE`. Without `WHERE`, `UPDATE` or `DELETE` applies to all rows.

### Additional lecture commands

- `DATE '2026-11-13'` is a date literal. `CURRENT_DATE` gives today's date.
- In the `psql` client, `\du` lists roles and `\c` changes the database connection. An administrator can grant read access with `GRANT SELECT` and remove that grant with `REVOKE SELECT`.
- In application code, use a parameter such as `WHERE student_name = $1` and pass the name separately as a value.
