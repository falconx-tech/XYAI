# Week 1 | ملخص العملي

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
