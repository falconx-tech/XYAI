# Week 1 | ملخص العملي

## ١. من وصف المسألة إلى ERD

استخرج الكيانات وصفاتها، ثم اسأل عن عدد الارتباطات من الجهتين. في هذا التمرين، لكل مادة محاضر واحد، ويمكن للمحاضر تدريس عدة مواد. الطالب يسجّل في عدة مواد، والمادة تقبل عدة طلاب.

| العلاقة | تطبيقها في الجداول |
|---|---|
| المحاضر والمادة **1:N** | ضع `lecturer_id` مفتاحًا أجنبيًا في `Module`. |
| الطالب والمادة **M:N** | أنشئ جدولًا وسيطًا `Enrollment` بمفتاحين أجنبيين، `student_id` و`module_id`. يمكن أن يكون الزوج مفتاح الجدول الأساسي. |
| الطالب والملف الشخصي **1:1** | مفتاح أجنبي مع `UNIQUE` يفرض ارتباطًا واحدًا كحد أقصى. أضف `NOT NULL` إذا كان المرجع إلزاميًا في هذا الطرف. |

في رسم **Crow’s Foot**، الدائرة تعني صفرًا، والخط واحدًا، والشوكة عدة. اقرأ رموز الطرف المقابل لتعرف كم سجلًا منه يمكن ربطه بسجل واحد من طرفك.

## ٢. حوّل النموذج إلى JDL

اختر وضع **JDL ERD (mermaidjs)** في Instate، ثم الصق الكود وشاهد الرسم.

```jdl
enum StudentStatus {
  ACTIVE, INACTIVE
}

entity Student {
  name String required minlength(2) maxlength(80),
  email String required unique,
  status StudentStatus required
}

entity Lecturer {
  name String required
}

entity Module {
  title String required,
  credits Integer min(1) max(60)
}

relationship ManyToOne {
  Module{lecturer required} to Lecturer
}

relationship ManyToMany {
  Student{modules} to Module{students}
}
```

- **الأنواع والقيود** — `String` للنص، و`Integer` للأعداد الصحيحة، و`LocalDate` للتاريخ، و`BigDecimal` للقيم العشرية الدقيقة. `required` يجعل الحقل إلزاميًا، و`unique` يمنع التكرار. `minlength` و`maxlength` لطول النص، و`min` و`max` للحدود العددية. حقل `status` يأخذ إحدى القيم المعرّفة في `StudentStatus`.
- **الاتجاه** — `Module{lecturer required} to Lecturer` يتيح الوصول من المادة إلى محاضرها. وفي `ManyToMany` سمّينا الحقلين `modules` و`students`، لذلك يمكن التنقّل في الاتجاهين.
- **تحقّق من الرسم** — يظهر **ثلاثة كيانات** وعلاقتان بين الكيانات. يظهر `StudentStatus` كنوع تعداد، وقد يرسمه المحرر بجانب الكيانات.

---

# Week 1 | Practical summary

## 1. Turn the requirements into an ERD

Identify the entities and their attributes. Check the relationship in both directions. In this exercise, each module has one lecturer, and a lecturer can teach many modules. A student can enrol in several modules, and a module can have several students.

| Relationship | Table design |
|---|---|
| Lecturer and module **1:N** | Put the `lecturer_id` foreign key in `Module`. |
| Student and module **M:N** | Add a junction table, `Enrollment`, with `student_id` and `module_id` as foreign keys. The pair can serve as its primary key. |
| Student and profile **1:1** | A foreign key with `UNIQUE` limits the relationship to one match. Add `NOT NULL` when the reference on that side is mandatory. |

In **Crow’s Foot** notation, a circle means zero, a bar means one, and the fork means many. Read the symbols at the opposite end to see how many records there can link to one record on your side.

## 2. Express the model in JDL

Select **JDL ERD (mermaidjs)** in Instate and paste the JDL block above to generate the diagram.

- **Types and constraints** — Use `String` for text, `Integer` for whole numbers, `LocalDate` for dates, and `BigDecimal` for exact decimals. `required` makes a field mandatory and `unique` prevents duplicates. `minlength` and `maxlength` limit text length, while `min` and `max` set numeric bounds. The `status` field accepts a value declared in `StudentStatus`.
- **Direction** — `Module{lecturer required} to Lecturer` lets a module navigate to its lecturer. The `ManyToMany` declaration names both fields, `modules` and `students`, so navigation works in both directions.
- **Check the diagram** — Expect **three entities** and two relationships between them. The editor may also show the `StudentStatus` enum alongside the entities.
