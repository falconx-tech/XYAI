# Week 1 | أساسيات قواعد البيانات وER وJDL

## قواعد البيانات

- **Database** مجموعة منظّمة من البيانات المترابطة. **DBMS** برنامج ينشئ قاعدة البيانات ويديرها، مثل PostgreSQL.
- **Relational model** يمثّل البيانات في جداول ويستخدم SQL. **Graph model** يمثّلها بعُقد وروابط، مثل Neo4j مع Cypher.
- يساعد الـDBMS في تطبيق القيود، وتقليل التكرار، وتنظيم وصول عدة مستخدمين، والاستعادة بعد الأعطال.
- **Schema** تعريف البنية والقيود. **Instance** البيانات الموجودة في لحظة معيّنة. إضافة طالب تغيّر الـInstance، وإضافة عمود تغيّر الـSchema.
- مستويات التجريد هي **External** لما يراه المستخدم، و**Conceptual** للبنية المنطقية، و**Internal** لطريقة التخزين.
- **Relation** جدول، و**Tuple** صف، و**Attribute** عمود، و**Domain** مجموعة القيم المسموح بها. يحتفظ **DBMS catalog** بوصف الجداول والأعمدة والقيود.

## المفاتيح والمعاملات

| المصطلح | المعنى |
|---|---|
| Primary Key | يعرّف كل صف بقيمة فريدة وإلزامية، وقد يتكوّن من أكثر من عمود. |
| Foreign Key | يشير إلى مفتاح أساسي أو فريد في جدول مرتبط. |
| UNIQUE / NOT NULL | الأول يمنع تكرار القيم، والثاني يشترط وجود قيمة. |
| CHECK / DEFAULT | الأول يفرض شرطًا، والثاني يملأ القيمة عند ترك العمود خارج الإدخال. |

**Transaction** مجموعة عمليات تُعامل كوحدة واحدة. في تحويل بنكي، تشمل الخصم والإضافة معًا. خصائص **ACID** هي **Atomicity** لتنفيذ الكل أو التراجع، و**Consistency** لحفظ القيود، و**Isolation** لتنظيم التزامن، و**Durability** لبقاء التغييرات بعد اعتمادها.

## نمذجة ER

**Entity Type** فئة مثل Student، و**Entity Instance** طالب محدد، و**Relationship** رابط بين الكيانات. يمكن أن تكون الصفة بسيطة، مركّبة مثل العنوان، متعددة القيم مثل أرقام الهاتف، أو مشتقة مثل العمر من تاريخ الميلاد.

| العلاقة | مثال وتحويلها إلى جداول |
|---|---|
| 1:1 | طالب وملف شخصي. يمكن فرض الحد الأقصى بربط مفتاح أجنبي فريد. |
| 1:N | قسم وطلاب. يوضع المفتاح الأجنبي في جدول الطلاب. |
| M:N | طلاب ومواد. يُستخدم جدول وسيط مثل Enrollment بمفتاح أجنبي لكل طرف. |

تحدد **Cardinality** عدد الارتباطات، وتبيّن رموز الحد الأدنى والأقصى إن كانت المشاركة اختيارية أو إلزامية. `0..1` اختياري بحد أقصى واحد، و`1..1` واحد إلزامي، و`0..N` صفر أو أكثر، و`1..N` واحد أو أكثر.

ابدأ بالمتطلبات ثم ارسم ER وحوّل النموذج إلى جداول وقيود، وراجع التكرار والقيم المفقودة قبل اختيار تفاصيل التخزين.

## مثال JDL

**JDL** تعني JHipster Domain Language. نستخدم `entity` لتعريف الكيان، و`enum` لحصر القيم، و`relationship` لتعريف العلاقة.

```jdl
enum StudentStatus {
  ACTIVE, INACTIVE
}

entity Student {
  name String required minlength(2),
  status StudentStatus required
}

entity Department {
  name String required
}

relationship ManyToOne {
  Student{department required} to Department
}
```

من الطالب إلى القسم العلاقة **ManyToOne**. الحقل `department` يتيح الوصول من الطالب إلى قسمه. لو أضفت `{students}` بعد `Department` في العلاقة، يصير التنقّل في الاتجاهين. هذا هو الفرق بين **Unidirectional** و**Bidirectional**.

مصدر المراجعة: محاضرة Week 1 عن قواعد البيانات وER وJDL.

---

# Week 1 | Database Fundamentals, ER and JDL

## Database fundamentals

- A **database** is an organised collection of related data. A **DBMS** (Database Management System), such as PostgreSQL, creates and manages databases.
- The **relational model** represents data in tables and uses SQL. The **graph model** represents data as nodes and relationships, as in Neo4j with Cypher.
- A DBMS helps enforce constraints, reduce redundancy, coordinate concurrent access, and recover from failures.
- A **schema** defines the structure and constraints. An **instance** is the data at a given moment. Adding a student changes the instance. Adding a column changes the schema.
- The **external** level describes what users see, the **conceptual** level describes the logical structure, and the **internal** level describes how data is stored.
- A **relation** is a table, a **tuple** is a row, an **attribute** is a column, and a **domain** is the set of allowed values. The **DBMS catalog** stores descriptions of tables, columns and constraints.

## Keys and transactions

| Term | Meaning |
|---|---|
| Primary Key | Uniquely identifies each row, requires a value, and can span multiple columns. |
| Foreign Key | References a primary or unique key in a related table. |
| UNIQUE / NOT NULL | `UNIQUE` prevents duplicate values. `NOT NULL` requires a value. |
| CHECK / DEFAULT | `CHECK` enforces a condition. `DEFAULT` supplies a value when the column is omitted from an insert. |

A **transaction** treats a set of operations as one unit. A bank transfer includes both the debit and the credit. **ACID** stands for **Atomicity** (all changes succeed together or are rolled back), **Consistency** (the transaction preserves integrity rules), **Isolation** (concurrent transactions are kept from interfering unsafely), and **Durability** (committed changes survive failures).

## ER modelling

An **entity type** is a category such as Student. An **entity instance** is a particular student. A **relationship** links entities. An attribute may be simple, composite like an address, multivalued like phone numbers, or derived like age from date of birth.

| Relationship | Example and table design |
|---|---|
| 1:1 | Student and profile. A unique foreign key can enforce at most one match. |
| 1:N | Department and students. Put the foreign key in the student table. |
| M:N | Students and modules. Use a junction table such as Enrollment, with a foreign key for each side. |

**Cardinality** describes how many instances can participate in a relationship. `0..1` means zero or one, `1..1` exactly one, `0..N` zero or more, and `1..N` one or more.

Start with requirements, draw the ER model, then translate it into tables and constraints. Review redundancy and missing values before choosing storage details.

## JDL example

**JDL** stands for **JHipster Domain Language**. Use `entity` to define an entity, `enum` to list allowed values, and `relationship` to define a link.

```jdl
enum StudentStatus {
  ACTIVE, INACTIVE
}

entity Student {
  name String required minlength(2),
  status StudentStatus required
}

entity Department {
  name String required
}

relationship ManyToOne {
  Student{department required} to Department
}
```

The relationship from Student to Department is **ManyToOne**. The `department` field lets you navigate from a student to their department. Adding `{students}` after `Department` also lets you navigate from a department to its students. These are **unidirectional** and **bidirectional** navigation, respectively.

Based on the Week 1 lecture on databases, ER and JDL.
