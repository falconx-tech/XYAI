# Week 2 | ملخص النظري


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
