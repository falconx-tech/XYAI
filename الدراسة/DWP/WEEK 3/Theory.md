# Week 3 | Theory summary

## 1. Import data and change tables

- **CSV** uses commas and **TSV** uses tabs. **JSON** uses objects and arrays, and **XML** uses tags. Quote a CSV field that contains a comma, such as `"Smith, Jr."`.
- **HEADER** skips the header line. Values follow the order of the target columns. Import appends rows, and an existing primary key value causes a duplicate-key error.
- **ALTER TABLE** changes the table structure. **UPDATE** changes existing values. A **foreign key** references an existing key, and **NOT NULL** makes the reference mandatory.
- **ON DELETE CASCADE** removes dependent rows when the referenced row is deleted. **ON UPDATE CASCADE** copies a change to the referenced key into the dependent rows.
- **DEFAULT** supplies a value when an insert omits the column. An explicit **NULL** is stored if the column allows it.
- An **index** can speed up lookups and adds storage and write costs. PostgreSQL automatically indexes **PRIMARY KEY** and **UNIQUE** constraints. Add an index on the referencing foreign-key column when needed.

## 2. Aggregates, grouping and sorting

- **COUNT(*)** counts all rows. **COUNT(column)** counts non-null values. **SUM**, **AVG**, **MIN** and **MAX** ignore **NULL**. For 10, 20 and NULL, the two counts are 3 and 2, the sum is 30, and the average is 15.
- **WHERE** filters rows, **GROUP BY** groups them by shared values, and **HAVING** filters groups. **ORDER BY** sorts the result. **ASC** is ascending and **DESC** is descending.
- **AS** names a result column and **ROUND** rounds a number. Subtracting the due date from the completion date gives the difference in days. A positive result means late.

## 3. JOIN and views

| Type | Rows returned |
|---|---|
| INNER JOIN | Matching pairs only. Plain JOIN gives the same result. |
| LEFT JOIN | Every left row with its right matches. |
| RIGHT JOIN | Every right row with its left matches. |
| FULL JOIN | Matching pairs and unmatched rows from both sides. |

For a simple join, the table after **FROM** is the left side and the table after **JOIN** is the right side. **ON** specifies the match condition. Aliases such as **o** and **t** identify the source of each column. An unmatched side in an outer join has **NULL** values.

An ordinary **view** stores a named query definition and reads current table data when queried. In the **psql** client, `\dv` lists visible views.

## 4. Prepared statements and procedural SQL

- **PREPARE** defines a statement with a fixed structure. **EXECUTE** supplies a value for a parameter such as `$1` in the same session. **Dynamic SQL** determines the command text at runtime.
- **DELETE** removes rows selected by **WHERE**, or all rows when the condition is omitted. **TRUNCATE** empties the table and keeps its structure. **DROP TABLE** removes the table and its data.
- In **PL/pgSQL**, **DO** runs an anonymous block once per call. **FOR** can loop through query rows. **EXECUTE ... USING** passes values to a dynamic command.
- **RETURN** ends a function. In a set-returning function, **RETURN NEXT** appends one result, **RETURN QUERY** appends query rows, and execution continues. **RETURN QUERY EXECUTE** uses a dynamic query.
