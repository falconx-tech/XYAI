# Week 2 | ملخص النظري

## التطبيع والاعتماد الوظيفي

يقلّل **Normalisation** تكرار المعلومات ويعالج مشكلات الإضافة والتعديل والحذف.

- **Insertion anomaly** — ما تقدر تضيف مادة جديدة إلا بعد تسجيل طالب فيها.
- **Update anomaly** — يتغيّر اسم المادة في بعض الصفوف وتبقى نسخ قديمة في صفوف أخرى.
- **Deletion anomaly** — حذف آخر تسجيل في المادة يحذف معلومات المادة نفسها.

في **Functional Dependency**، الرمز `X → Y` يعني أن نفس قيمة `X` تحدد نفس قيمة `Y`. في `StudentID → StudentName`، لكل رقم طالب اسم محدد، ويمكن لطالبين برقمين مختلفين أن يشتركا في الاسم.

| الشكل | الفكرة | مثال |
|---|---|---|
| **1NF** | قيمة واحدة في كل خلية. | خزّن أرقام الهاتف في صفوف منفصلة مرتبطة بالطالب. |
| **2NF** | يتحقق 1NF وتعتمد كل صفة غير مفتاحية على كل مفتاح مرشّح اعتمادًا كاملًا. | مفتاح التسجيل هو `(StudentID, ClassID)`. الدرجة تعتمد على الاثنين (**Full**)، واسم الطالب يعتمد على `StudentID` وحده (**Partial**)، فيُنقل إلى جدول الطلاب. |
| **3NF** | في أمثلة المقرر، يتحقق 2NF ونفصل المعلومة التي تعتمد على المفتاح عبر عمود غير مفتاحي. | في `StudentID → DepartmentID → DepartmentName` الاعتماد **Transitive**. نخزّن اسم القسم في `Department` ونُبقي رقمه في `Student` للربط. |

**Candidate Key** يميّز كل صف بأعمدة لا يمكن حذف أي واحد منها مع بقاء التمييز. **Primary Key** هو المفتاح المرشّح الذي نختاره. **Foreign Key** يربط الجداول بعد فصلها.

## PostgreSQL والصلاحيات

- **PostgreSQL** نظام لإدارة قواعد البيانات. `psql` واجهة أوامر و**pgAdmin** واجهة رسومية.
- الترتيب هو **Server → Database → Schema → Table**. في `public.student`، ‏`public` اسم الـSchema و`student` اسم الجدول.
- **Role** حساب أو مجموعة صلاحيات. `GRANT` يمنح صلاحية، و`REVOKE` يسحب ذلك المنح. **Least Privilege** يعني إعطاء أقل صلاحيات تكفي للمهمة، مثل `SELECT` للقراءة.

## أساسيات SQL

- **CRUD** يقابل `INSERT` للإضافة، و`SELECT` للقراءة، و`UPDATE` للتعديل، و`DELETE` للحذف. تحدّد `WHERE` الصفوف المعنيّة. بدونها، يستهدف `UPDATE` و`DELETE` كل الصفوف.
- `'Ali'` قيمة نصية، و`"StudentName"` اسم معرّف. تعني `NULL` أن القيمة مفقودة أو غير معروفة، ونختبرها بـ`IS NULL` أو `IS NOT NULL`.
- **SQL Injection** يحدث عندما يُفسَّر إدخال المستخدم كجزء من أمر SQL. استخدم **Parameterized Queries** لتمرير القيم منفصلة عن نص الاستعلام.

---

# Week 2 | Theory summary

## Normalisation and functional dependencies

**Normalisation** reduces repeated facts and helps prevent three types of anomaly.

- **Insertion anomaly** — You cannot add a class until a student enrols in it.
- **Update anomaly** — Renaming the class in some rows leaves older copies elsewhere.
- **Deletion anomaly** — Deleting the last enrolment also removes information about the class.

A **functional dependency** `X → Y` means the same value of `X` always determines the same value of `Y`. In `StudentID → StudentName`, a student ID determines a name. Different IDs can share the same name.

| Form | Rule | Example |
|---|---|---|
| **1NF** | Store one value per cell. | Store each phone number in a separate row linked to the student. |
| **2NF** | Meet 1NF and ensure that each attribute outside all candidate keys depends on each candidate key in full. | With key `(StudentID, ClassID)`, a grade needs both IDs (**full**). A student name needs only `StudentID` (**partial**), so store it in the student table. |
| **3NF** | In the course examples, meet 2NF and separate facts that depend on a key through another non-key attribute. | `StudentID → DepartmentID → DepartmentName` is **transitive**. Store the department name in `Department` and retain its ID in `Student` to link them. |

A **candidate key** uniquely identifies a row and has no redundant columns. The **primary key** is the chosen candidate key. A **foreign key** links the resulting tables.

## PostgreSQL and privileges

- **PostgreSQL** is a DBMS. `psql` is a command-line client and **pgAdmin** is a graphical client.
- The hierarchy is **Server → Database → Schema → Table**. In `public.student`, `public` names the schema and `student` names the table.
- A **role** represents an account or a set of privileges. `GRANT` gives a privilege and `REVOKE` removes that grant. **Least privilege** means giving only what the task needs, such as `SELECT` for reading.

## SQL fundamentals

- **CRUD** maps to `INSERT`, `SELECT`, `UPDATE` and `DELETE`. `WHERE` selects which rows to target. Without it, `UPDATE` and `DELETE` target every row.
- `'Ali'` is a string literal and `"StudentName"` is an identifier. `NULL` represents a missing or unknown value. Test it with `IS NULL` or `IS NOT NULL`.
- **SQL injection** occurs when user input is interpreted as part of an SQL command. Use **parameterised queries** to pass values separately from the query text.
