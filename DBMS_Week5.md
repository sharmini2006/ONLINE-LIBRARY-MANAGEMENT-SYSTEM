# WEEK 5 – Populating and Maintaining the Database with DML

**Course:** DBMS  
**Project:** Online Library Management System  
**Topic:** INSERT, UPDATE and DELETE with Referential Integrity

---

## Introduction

In Week 4, we created the tables for the Online Library Management System. In this week, we add sample records to those tables and learn how to manage the stored information using Data Manipulation Language (DML).

The three main DML commands covered here are `INSERT`, `UPDATE` and `DELETE`. Unlike DDL commands, DML changes are not automatically committed. We use `COMMIT` to save changes permanently and `ROLLBACK` to cancel changes that have not yet been committed.

We will also see how foreign-key constraints help prevent invalid or incomplete relationships between tables.

## 1. Adding Records with INSERT

The `INSERT` command is used to add new rows to a table.

**General syntax:**

```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

When tables are connected through foreign keys, insert records into the parent tables first. Then insert records into the child tables that refer to them.

### 1.1 Inserting Data into Lookup Tables

The following statements add sample categories, publishers, authors and user roles.

```sql
-- Add book categories
INSERT INTO category
VALUES (1, 'Fiction', 'Novels and short stories');

INSERT INTO category
VALUES (2, 'Science', 'Physics, chemistry, biology');

INSERT INTO category
VALUES (3, 'Computer Science', 'Programming and databases');

-- Add publisher details
INSERT INTO publisher
VALUES (1, 'Penguin Books', '011-4522100', 'New Delhi', 'contact@penguin.com');

INSERT INTO publisher
VALUES (2, 'Pearson Education', '022-6112400', 'Chennai', 'info@pearson.com');

-- Add author information
INSERT INTO author
VALUES (1, 'R.K. Narayan', 'Indian author known for Malgudi Days.');

INSERT INTO author
VALUES (2, 'Elmasri & Navathe', 'Authors of Fundamentals of Database Systems.');

-- Add user roles
INSERT INTO user_role
VALUES (1, 'ADMIN');

INSERT INTO user_role
VALUES (2, 'LIBRARIAN');

INSERT INTO user_role
VALUES (3, 'MEMBER');
```

### 1.2 Inserting Books and Author Links

The `BOOK` table stores book details. The `BOOK_AUTHOR` table connects each book with its author.

```sql
-- Insert book records
INSERT INTO book
VALUES (101, '9780143039646', 'Malgudi Days', 1, 1, 250.00, 5, 5);

INSERT INTO book
VALUES (102, '9780133970777', 'Fundamentals of Database Systems', 3, 2, 899.00, 3, 3);

INSERT INTO book
VALUES (103, '9780140283340', 'The Guide', 1, 1, 220.00, 4, 4);

-- Connect books with their authors
INSERT INTO book_author VALUES (101, 1);
INSERT INTO book_author VALUES (103, 1);
INSERT INTO book_author VALUES (102, 2);
```

### 1.3 Inserting Login and Member Details

First, add login accounts to `LIB_USER`. Then add the related member information to `MEMBER`.

```sql
-- Insert user accounts
INSERT INTO lib_user
VALUES (1, 'admin', 'admin@123', 1, 'admin@library.edu', SYSDATE);

INSERT INTO lib_user
VALUES (2, 'lib_anitha', 'lib@321', 2, 'anitha@library.edu', SYSDATE);

INSERT INTO lib_user
VALUES (3, 'stud_ravi', 'ravi@456', 3, 'ravi@student.edu', SYSDATE);

-- Insert library members
INSERT INTO member
(member_id, member_name, dob, address, phone, email,
 membership_date, membership_type, user_id)
VALUES
(201, 'Ravi Kumar', DATE '2004-05-12', 'Erode, TN', '9876543210',
 'ravi@student.edu', SYSDATE, 'STUDENT', 3);

INSERT INTO member
(member_id, member_name, dob, address, phone, email,
 membership_date, membership_type, user_id)
VALUES
(202, 'Dr. Meena S', DATE '1980-09-03', 'Erode, TN', '9876501234',
 'meena@faculty.edu', SYSDATE, 'FACULTY', NULL);
```

### 1.4 Inserting Issue, Return and Fine Details

These statements record book borrowing, returning and the related fine.

```sql
-- Record a returned book
INSERT INTO book_issue
(issue_id, book_id, member_id, issue_date, due_date, status)
VALUES (5001, 101, 201, SYSDATE - 10, SYSDATE - 3, 'RETURNED');

-- Record a book that is still issued
INSERT INTO book_issue
(issue_id, book_id, member_id, issue_date, due_date, status)
VALUES (5002, 102, 202, SYSDATE - 5, SYSDATE + 9, 'ISSUED');

-- Add the return record for issue 5001
INSERT INTO book_return
VALUES (7001, 5001, SYSDATE - 1);

-- Add the fine information
INSERT INTO fine
VALUES (9001, 7001, 20.00, 'UNPAID', NULL);

-- Save all pending insert operations
COMMIT;
```

`COMMIT` saves the inserted records permanently. Before committing, the current session can still undo its pending DML changes with `ROLLBACK`.

## 2. Changing Existing Records with UPDATE

The `UPDATE` command changes values in rows that are already stored in a table.

**General syntax:**

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

The `WHERE` condition identifies which rows should be changed. If it is left out, every row in the table may be updated.

### UPDATE examples

**Change a fine's payment status:**

```sql
UPDATE fine
SET payment_status = 'PAID',
    payment_date = SYSDATE
WHERE fine_id = 9001;
```

**Decrease the available book count after issuing a book:**

```sql
UPDATE book
SET available_copies = available_copies - 1
WHERE book_id = 102;
```

**Increase the available count after a book is returned:**

```sql
UPDATE book
SET available_copies = available_copies + 1
WHERE book_id = 101;
```

**Correct a member's phone number:**

```sql
UPDATE member
SET phone = '9998887770'
WHERE member_id = 201;
```

Save the changes after checking the updated records:

```sql
COMMIT;
```

In these examples, the available-copy count is changed manually. The Week 5 notes explain that a database trigger will be introduced in Weeks 12–13 to automate this type of update.

## 3. Removing Records with DELETE

The `DELETE` command removes rows from a table. It does not remove the table structure.

**General syntax:**

```sql
DELETE FROM table_name
WHERE condition;
```

For example, to remove one author link from the `BOOK_AUTHOR` table:

```sql
DELETE FROM book_author
WHERE book_id = 103
  AND author_id = 1;

COMMIT;
```

Always check the `WHERE` condition before running a DELETE statement. Without a condition, all rows in the table are deleted.

## 4. Referential Integrity and DELETE

A foreign key maintains a relationship between a parent table and a child table. Oracle prevents the deletion of a parent row when a child row still refers to it, unless the relationship has been configured to allow cascading deletion.

For example, member `201` has a related record in `BOOK_ISSUE`. Trying to delete that member directly can produce an integrity-constraint error.

```sql
DELETE FROM member
WHERE member_id = 201;

-- Oracle may report ORA-02292 because a child record exists.
```

This protection prevents child records from referring to a parent record that no longer exists.

### 4.1 Method One: Delete Child Records First

Delete dependent records in reverse relationship order, starting with the most dependent child table.

```sql
-- Remove fine records connected to this member's returns
DELETE FROM fine
WHERE return_id IN (
    SELECT return_id
    FROM book_return
    WHERE issue_id IN (
        SELECT issue_id
        FROM book_issue
        WHERE member_id = 201
    )
);

-- Remove return records
DELETE FROM book_return
WHERE issue_id IN (
    SELECT issue_id
    FROM book_issue
    WHERE member_id = 201
);

-- Remove issue records
DELETE FROM book_issue
WHERE member_id = 201;

-- Remove the member record
DELETE FROM member
WHERE member_id = 201;

COMMIT;
```

This approach removes child records before deleting the parent record.

### 4.2 Method Two: Use ON DELETE CASCADE

Another option is to define a foreign key with `ON DELETE CASCADE`. When a parent row is deleted, Oracle automatically deletes the child rows that reference it.

The following example changes the foreign key on `BOOK_ISSUE`:

```sql
ALTER TABLE book_issue
DROP CONSTRAINT fk_issue_member;

ALTER TABLE book_issue
ADD CONSTRAINT fk_issue_member
FOREIGN KEY (member_id)
REFERENCES member(member_id)
ON DELETE CASCADE;
```

**Important:** Cascading deletion should be used carefully. In a library system, deleting a member could also remove their borrowing records. Keeping the history may be important, so deleting child records manually or preventing the parent deletion can be safer.

## 5. Good Practices for Maintaining Data

Follow these points while inserting, updating and deleting database records:

1. Insert parent-table records before inserting related child-table records.
2. Delete child records before deleting their parent records when cascade deletion is not enabled.
3. Use a suitable `WHERE` condition with `UPDATE` and `DELETE`.
4. Use `COMMIT` after checking a set of related changes that should be saved.
5. Use `ROLLBACK` to cancel uncommitted DML changes when an error is found.
6. Use constraints such as `CHECK` and `UNIQUE` to prevent invalid or duplicate data.
7. Keep values such as `available_copies` consistent when books are issued or returned.

### COMMIT and ROLLBACK

| Command | Function |
|---|---|
| `COMMIT` | Saves pending DML changes permanently. |
| `ROLLBACK` | Cancels pending DML changes that have not been committed. |

Remember the difference from Week 4: DML changes can be committed or rolled back, while Oracle DDL statements perform an implicit commit.

## 6. Practical Exercise

Try these activities in your own Oracle database:

1. Insert at least 3–5 sample records into each of the eleven tables.
2. Update a member's phone number and check the result.
3. Change a fine's payment status to `PAID`.
4. Try deleting a category or publisher that is still referenced by a book.
5. Observe the Oracle error caused by the foreign-key relationship.
6. Resolve the relationship correctly and record the result for your lab work.

The error message can be kept as evidence that referential integrity is working.

## Conclusion

In Week 5, we added sample records to the Online Library Management System using `INSERT`, changed existing information with `UPDATE`, and removed selected records with `DELETE`.

We also learned why parent and child records must be handled in the correct order. Foreign-key constraints protect related data, while `COMMIT` and `ROLLBACK` help control pending changes. In the next week, we will use SQL functions, operators and joins to retrieve information from the populated database.
