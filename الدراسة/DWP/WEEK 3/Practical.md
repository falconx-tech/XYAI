# Week 3 | Practical summary

Choose **PostgreSQL** and start in a fresh practice database. Run each SQL block once, in order.

## 1. Set up the tables

Create the owners and tasks, then add the foreign key, the due date default and an index on the task owner ID. To practise CSV import in psql, follow the alternative below.

```sql
CREATE TABLE w3_owner (
  owner_id INTEGER PRIMARY KEY,
  name VARCHAR(50)
);

INSERT INTO w3_owner VALUES
  (1, 'Alice'), (2, 'Bob'), (3, 'Charlie');

CREATE TABLE w3_task (
  task_id INTEGER PRIMARY KEY,
  description TEXT,
  owner_id INTEGER,
  due_date DATE,
  completion_date DATE
);

INSERT INTO w3_task VALUES
  (101, 'Fix bug',    1, DATE '2026-10-10', DATE '2026-10-12'),
  (102, 'Write docs', 1, DATE '2026-10-11', NULL),
  (103, 'Set up DB',  2, DATE '2026-10-12', DATE '2026-10-11'),
  (104, 'Unassigned', NULL, DATE '2026-10-13', NULL);

ALTER TABLE w3_task ADD CONSTRAINT w3_task_owner_fk
  FOREIGN KEY (owner_id) REFERENCES w3_owner(owner_id)
  ON UPDATE CASCADE ON DELETE CASCADE;

ALTER TABLE w3_task
  ALTER COLUMN due_date SET DEFAULT (CURRENT_DATE + 7);

CREATE INDEX w3_task_owner_idx ON w3_task(owner_id);
```

After setup, there are 3 owners and 4 tasks. Task 104 has no owner.

### Import the owners from CSV in psql

Run the CREATE TABLE statement for w3_owner first. Save the data below as owners.csv. Change the path in the copy command, run it in psql in place of the owner INSERT, then continue from CREATE TABLE w3_task.

```csv
owner_id,name
1,Alice
2,Bob
3,Charlie
```

```text
\copy w3_owner FROM 'C:/study/owners.csv' CSV HEADER
```

## 2. Aggregate, filter and sort

```sql
CREATE TABLE w3_sales (category TEXT, amount NUMERIC(10, 2));

INSERT INTO w3_sales VALUES
  ('Books', 10), ('Books', 20), ('Books', NULL),
  ('Electronics', 50), ('Electronics', 80), ('Clothes', 40);

SELECT COUNT(*) AS row_count, COUNT(amount) AS amount_count,
       SUM(amount) AS total, ROUND(AVG(amount), 2) AS average,
       MIN(amount) AS lowest, MAX(amount) AS highest
FROM w3_sales;

SELECT category, SUM(amount) AS total_sales
FROM w3_sales
WHERE amount >= 20
GROUP BY category
HAVING SUM(amount) > 30
ORDER BY total_sales DESC;

SELECT task_id, completion_date - due_date AS days_late
FROM w3_task
ORDER BY task_id;
```

- The aggregate query returns 6 rows, 5 amounts, a total of 200, an average of 40, a minimum of 10 and a maximum of 80.
- The grouped query returns **Electronics 130**, then **Clothes 40**.
- The date differences for tasks 101 through 104 are 2, NULL, -1 and NULL.

## 3. Join the tables and create a view

```sql
SELECT o.name AS owner_name, t.task_id, t.description
FROM w3_owner AS o
INNER JOIN w3_task AS t ON o.owner_id = t.owner_id
ORDER BY t.task_id, o.owner_id;

CREATE VIEW alice_tasks AS
SELECT task_id, description
FROM w3_task
WHERE owner_id = 1;

SELECT * FROM alice_tasks ORDER BY task_id;
```

Change the join type in the first SELECT to compare results.

| Join | Rows | Additional rows compared with INNER JOIN |
|---|---:|---|
| INNER | 3 | None |
| LEFT | 4 | Charlie, who has no task |
| RIGHT | 4 | Task 104, which has no owner |
| FULL | 5 | Charlie and task 104 |

The view returns Alice's tasks **101 and 102**.

## 4. Run prepared statements and PL/pgSQL

### Prepare and execute a query

Run PREPARE and both EXECUTE calls in the same session.

```sql
PREPARE tasks_by_owner (INTEGER) AS
SELECT task_id FROM w3_task WHERE owner_id = $1 ORDER BY task_id;

EXECUTE tasks_by_owner(1);
EXECUTE tasks_by_owner(2);
```

Owner 1 returns **101 and 102**. Owner 2 returns **103**.

### Run a loop

```sql
DO $$
DECLARE r RECORD;
BEGIN
  FOR r IN SELECT task_id FROM w3_task WHERE owner_id = 1 LOOP
    EXECUTE 'UPDATE w3_task SET due_date = due_date + 7
             WHERE task_id = $1' USING r.task_id;
  END LOOP;
END;
$$;

SELECT task_id, due_date FROM w3_task
WHERE owner_id = 1 ORDER BY task_id;
```

One run adds seven days to Alice's deadlines. The new dates are **2026-10-17** and **2026-10-18**.

### Return rows from a function

```sql
CREATE FUNCTION w3_numbers()
RETURNS SETOF INTEGER LANGUAGE plpgsql AS $$
BEGIN
  RETURN NEXT 1;
  RETURN QUERY SELECT 2;
  RETURN;
END;
$$;

SELECT * FROM w3_numbers();
```

The function returns two rows containing **1** and **2**.

### Compare removal commands

```sql
CREATE TABLE w3_remove_demo (id INTEGER);
INSERT INTO w3_remove_demo VALUES (1), (2);

DELETE FROM w3_remove_demo WHERE id = 1;
SELECT COUNT(*) FROM w3_remove_demo;

TRUNCATE TABLE w3_remove_demo;
SELECT COUNT(*) FROM w3_remove_demo;

DROP TABLE w3_remove_demo;
```

The separate practice table has **1 row** after DELETE and **0 rows** after TRUNCATE. DROP then removes the table.
