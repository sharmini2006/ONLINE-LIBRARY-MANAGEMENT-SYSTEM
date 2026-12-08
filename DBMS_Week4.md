# WEEK 4 – Creating the Database with SQL DDL

**Course:** DBMS  
**Project:** Online Library Management System  
**Topic:** Oracle Data Types, Constraints, CREATE TABLE, ALTER TABLE, TRUNCATE and DROP

---

## Introduction

In Week 3, we planned the database structure for the Online Library Management System. In this week, we create that structure in Oracle using **Data Definition Language (DDL)**.

DDL commands are used to create database objects and change their structure. We will create the required tables, define suitable data types, and apply constraints to maintain correct and reliable data.

The main commands covered are `CREATE`, `ALTER`, `DROP`, `TRUNCATE` and `RENAME`.

## 1. Data Definition Language (DDL)

DDL is a group of SQL commands used to define and manage database structures.

| Command | Purpose |
|---|---|
| `CREATE TABLE` | Creates a new table with columns and constraints. |
| `ALTER TABLE` | Adds, removes or changes columns and constraints in an existing table. |
| `DROP TABLE` | Removes a table and its structure from the database. |
| `TRUNCATE TABLE` | Deletes all rows while keeping the table structure. |
| `RENAME` | Changes the name of a database object. |

**Important:** Oracle DDL statements perform an implicit commit. Therefore, successful DDL changes generally cannot be undone using `ROLLBACK`.

## 2. Oracle Data Types

A data type defines what kind of value can be stored in a column.

| Data type | Description | Example use in this project |
|---|---|---|
| `VARCHAR2(n)` | Stores variable-length text up to the specified size. | Names, addresses, email IDs and ISBN values |
| `NUMBER(p)` | Stores a number with up to `p` digits. | Book IDs and member IDs |
| `NUMBER(p,s)` | Stores a number with precision `p` and scale `s`. | Book price and fine amount |
| `DATE` | Stores date and time information. | Date of birth, issue date and due date |

For example, `NUMBER(8,2)` can store a value with up to eight digits in total, including two digits after the decimal point.

## 3. Order of Table Creation

Tables should be created in an order that respects their foreign-key relationships. A table referenced by another table should normally be created first.

Use the following order for the Online Library Management System:

1. `CATEGORY`, `PUBLISHER`, `AUTHOR` and `USER_ROLE`
2. `BOOK` – refers to `CATEGORY` and `PUBLISHER`
3. `BOOK_AUTHOR` – refers to `BOOK` and `AUTHOR`
4. `LIB_USER` – refers to `USER_ROLE`
5. `MEMBER` – refers to `LIB_USER`
6. `BOOK_ISSUE` – refers to `BOOK` and `MEMBER`
7. `BOOK_RETURN` – refers to `BOOK_ISSUE`
8. `FINE` – refers to `BOOK_RETURN`

This parent-first order helps avoid errors when Oracle checks foreign-key references.

## 4. Creating Tables with CREATE TABLE

The `CREATE TABLE` command creates a table and defines its columns, data types and constraints.

### 4.1 Lookup Tables

These tables store basic information used by other tables. They do not contain foreign keys in this design.

```sql
CREATE TABLE category (
    category_id NUMBER(6) PRIMARY KEY,
    category_name VARCHAR2(50) NOT NULL UNIQUE,
    description VARCHAR2(200)
);

CREATE TABLE publisher (
    publisher_id NUMBER(6) PRIMARY KEY,
    publisher_name VARCHAR2(100) NOT NULL,
    contact_no VARCHAR2(15),
    address VARCHAR2(200),
    email VARCHAR2(100) UNIQUE
);

CREATE TABLE author (
    author_id NUMBER(6) PRIMARY KEY,
    author_name VARCHAR2(100) NOT NULL,
    biography VARCHAR2(500)
);

CREATE TABLE user_role (
    role_id NUMBER(4) PRIMARY KEY,
    role_name VARCHAR2(30) NOT NULL UNIQUE
);
```

### 4.2 BOOK and BOOK_AUTHOR Tables

The `BOOK` table stores information about books. It connects each book with its category and publisher.

```sql
CREATE TABLE book (
    book_id NUMBER(6) PRIMARY KEY,
    isbn VARCHAR2(20) NOT NULL UNIQUE,
    title VARCHAR2(150) NOT NULL,
    category_id NUMBER(6),
    publisher_id NUMBER(6),
    price NUMBER(8,2) CHECK (price >= 0),
    total_copies NUMBER(4) DEFAULT 1 CHECK (total_copies >= 0),
    available_copies NUMBER(4) CHECK (available_copies >= 0),
    CONSTRAINT fk_book_category
        FOREIGN KEY (category_id) REFERENCES category(category_id),
    CONSTRAINT fk_book_publisher
        FOREIGN KEY (publisher_id) REFERENCES publisher(publisher_id)
);
```

The `BOOK_AUTHOR` table connects books and authors. A book may have more than one author, and an author may write more than one book.

```sql
CREATE TABLE book_author (
    book_id NUMBER(6),
    author_id NUMBER(6),
    CONSTRAINT pk_book_author PRIMARY KEY (book_id, author_id),
    CONSTRAINT fk_ba_book
        FOREIGN KEY (book_id) REFERENCES book(book_id),
    CONSTRAINT fk_ba_author
        FOREIGN KEY (author_id) REFERENCES author(author_id)
);
```

### 4.3 LIB_USER and MEMBER Tables

The `LIB_USER` table stores login details and the role assigned to each user. The `MEMBER` table stores library member information.

```sql
CREATE TABLE lib_user (
    user_id NUMBER(6) PRIMARY KEY,
    username VARCHAR2(30) NOT NULL UNIQUE,
    password VARCHAR2(100) NOT NULL,
    role_id NUMBER(4),
    email VARCHAR2(100) UNIQUE,
    created_date DATE DEFAULT SYSDATE,
    CONSTRAINT fk_user_role
        FOREIGN KEY (role_id) REFERENCES user_role(role_id)
);

CREATE TABLE member (
    member_id NUMBER(6) PRIMARY KEY,
    member_name VARCHAR2(100) NOT NULL,
    dob DATE,
    address VARCHAR2(200),
    phone VARCHAR2(15),
    email VARCHAR2(100) NOT NULL UNIQUE,
    membership_date DATE DEFAULT SYSDATE,
    membership_type VARCHAR2(20)
        CHECK (membership_type IN ('STUDENT', 'FACULTY')),
    user_id NUMBER(6),
    CONSTRAINT fk_member_user
        FOREIGN KEY (user_id) REFERENCES lib_user(user_id)
);
```

### 4.4 BOOK_ISSUE, BOOK_RETURN and FINE Tables

These tables manage book borrowing, returning and fine details.

```sql
CREATE TABLE book_issue (
    issue_id NUMBER(8) PRIMARY KEY,
    book_id NUMBER(6) NOT NULL,
    member_id NUMBER(6) NOT NULL,
    issue_date DATE DEFAULT SYSDATE NOT NULL,
    due_date DATE NOT NULL,
    status VARCHAR2(15) DEFAULT 'ISSUED'
        CHECK (status IN ('ISSUED', 'RETURNED')),
    CONSTRAINT fk_issue_book
        FOREIGN KEY (book_id) REFERENCES book(book_id),
    CONSTRAINT fk_issue_member
        FOREIGN KEY (member_id) REFERENCES member(member_id)
);

CREATE TABLE book_return (
    return_id NUMBER(8) PRIMARY KEY,
    issue_id NUMBER(8) NOT NULL UNIQUE,
    return_date DATE DEFAULT SYSDATE NOT NULL,
    CONSTRAINT fk_return_issue
        FOREIGN KEY (issue_id) REFERENCES book_issue(issue_id)
);

CREATE TABLE fine (
    fine_id NUMBER(8) PRIMARY KEY,
    return_id NUMBER(8) NOT NULL UNIQUE,
    fine_amount NUMBER(6,2) DEFAULT 0 CHECK (fine_amount >= 0),
    payment_status VARCHAR2(10) DEFAULT 'UNPAID'
        CHECK (payment_status IN ('PAID', 'UNPAID')),
    payment_date DATE,
    CONSTRAINT fk_fine_return
        FOREIGN KEY (return_id) REFERENCES book_return(return_id)
);
```

## 5. Constraints Used in the Tables

Constraints are rules applied to columns to protect the accuracy and consistency of data.

| Constraint | Meaning | Example |
|---|---|---|
| `PRIMARY KEY` | Uniquely identifies each row and does not allow NULL values. | `book_id` |
| `FOREIGN KEY` | Connects a column to a key in another table. | `category_id` in `BOOK` |
| `UNIQUE` | Prevents duplicate values in a column or column combination. | `isbn` |
| `NOT NULL` | Requires a value to be entered. | `member_name` |
| `CHECK` | Allows only values that satisfy a condition. | `price >= 0` |
| `DEFAULT` | Supplies a value when one is not provided during insertion. | `created_date DEFAULT SYSDATE` |

## 6. Modifying Tables with ALTER TABLE

The `ALTER TABLE` command changes the structure of a table after it has been created.

**Add a new column:**

```sql
ALTER TABLE member
ADD (mobile_alt VARCHAR2(15));
```

**Increase the size of an existing column:**

```sql
ALTER TABLE book
MODIFY (title VARCHAR2(200));
```

**Add a constraint:**

```sql
ALTER TABLE fine
ADD CONSTRAINT chk_fine_amount
CHECK (fine_amount >= 0);
```

**Remove a constraint:**

```sql
ALTER TABLE member
DROP CONSTRAINT fk_member_user;
```

**Rename a table:**

```sql
RENAME lib_user TO app_user;
```

## 7. TRUNCATE TABLE and DROP TABLE

Both commands are DDL commands, but they perform different actions.

**TRUNCATE TABLE** removes all rows from a table but keeps the table structure.

```sql
TRUNCATE TABLE book_issue;
```

**DROP TABLE** removes the table itself, including its data and structure.

```sql
DROP TABLE fine;
```

A table that is referenced by another table may not be dropped until the dependent foreign-key relationship is handled. The source example uses `CASCADE CONSTRAINTS`:

```sql
DROP TABLE book_return CASCADE CONSTRAINTS;
```

Use these commands carefully because they can permanently affect database objects or data.

## 8. Difference Between DELETE, TRUNCATE and DROP

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| SQL category | DML | DDL | DDL |
| Main purpose | Removes selected or all rows | Removes all rows | Removes the table |
| Table structure | Remains | Remains | Removed |
| WHERE condition | Supported | Not supported | Not applicable |
| Rollback in Oracle | Can be rolled back before commit | Cannot be rolled back | Cannot be rolled back |

## 9. Checking the Created Tables

After creating a table, use the `DESC` command in SQL*Plus or Oracle SQL Developer to view its columns and data types.

```sql
DESC category;
DESC book;
DESC member;
DESC book_issue;
```

Run the table creation scripts in the order given in Section 3. Check each table before moving to the next one.

## Conclusion

In Week 4, we implemented the Online Library Management System database structure using Oracle SQL DDL commands. We created the required tables, selected suitable data types and applied constraints such as PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK and NOT NULL.

We also practised changing table structures with `ALTER TABLE` and understood the difference between `DELETE`, `TRUNCATE` and `DROP`. These steps prepare the database for the next stage, where records can be inserted, updated and deleted using DML commands.
