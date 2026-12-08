# Week 3 – Designing the Relational Database Schema

**Project:** Online Library Management System  
**Course Code:** 2526K33B  
**Main areas:** Tables, keys, constraints and table relationships

---

## 1. Overview

For this part of the Online Library Management System, I have organised the information into related database tables. The aim is to decide what information each table should store and how the tables should be connected.

A **relational database schema** is the plan or structure of a relational database. It identifies the tables, their columns, data types, keys and rules.

The schema is important because it helps to:

- Store each type of information in a suitable table.
- Identify every record using a primary key.
- connect related records using foreign keys.
- Reduce duplicate and inconsistent data.
- Prepare the database for creating tables with Oracle SQL in Week 4.

## 2. Converting an ER Model into Tables

An Entity-Relationship (ER) model shows the entities and relationships in a system. When converting it into a relational schema, the following mapping rules are used.

| ER model element | How it is represented in tables |
|---|---|
| Strong entity | Create a table for the entity. Use its key attribute as the primary key. |
| Weak entity | Create a table that includes the owner's key and the weak entity's partial key. The owner's key is also a foreign key. |
| One-to-one (1:1) | Use a foreign key in one of the two tables. A `UNIQUE` constraint can be used to prevent multiple matching records. |
| One-to-many (1:N) | Add the primary key from the one-side table to the many-side table as a foreign key. |
| Many-to-many (M:N) | Create an additional junction table containing foreign keys to both tables. These keys can be combined as a composite primary key. |
| Multi-valued attribute | Store the values in a separate table and connect it to the original table using a foreign key. |

### Examples from this project

- A category can be connected to several books. Therefore, `category_id` is included in the `BOOK` table.
- A book can have several authors, and an author can contribute to several books. The `BOOK_AUTHOR` table handles this relationship.
- A book issue may have one return record at most. The `BOOK_RETURN` table stores the related `issue_id`.

## 3. Information Managed by the Library System

The system needs to keep information about books, people and library activities.

| Information area | Details stored |
|---|---|
| Book catalogue | Book title, ISBN, price and number of copies |
| Book classification | Category or genre of each book |
| Publishing details | Publisher name and contact information |
| Authors | Author names and biographies |
| User accounts | Username, password and assigned role |
| Members | Member details and membership type |
| Issue transactions | Which member borrowed which book and the due date |
| Returns | The date on which an issued book was returned |
| Fines | Fine amount and payment status |

The design follows these business rules:

1. A book may be written by more than one author. An author may also write multiple books.
2. Each book is assigned to one category and one publisher.
3. A member can borrow books on different occasions, so several issue records may belong to the same member.
4. An issue record can have no return yet or one return record.
5. A fine record is optional because not every returned book is late.
6. A member may have a linked login account.

## 4. Proposed Table Structure

I have divided the library information into eleven tables. Each table has its own purpose and key columns.

### 4.1 `CATEGORY` – Book categories

This table keeps the different categories used to organise the library collection. For example, books may be classified as Fiction, Science or Reference.

| Column | Data type | Rule |
|---|---|---|
| `category_id` | `NUMBER(6)` | Primary Key |
| `category_name` | `VARCHAR2(50)` | NOT NULL, UNIQUE |
| `description` | `VARCHAR2(200)` | Optional |

### 4.2 `PUBLISHER` – Publisher information

Publisher details are stored separately so that the same publisher's information does not need to be repeated for every book.

| Column | Data type | Rule |
|---|---|---|
| `publisher_id` | `NUMBER(6)` | Primary Key |
| `publisher_name` | `VARCHAR2(100)` | NOT NULL |
| `contact_no` | `VARCHAR2(15)` | Optional |
| `address` | `VARCHAR2(200)` | Optional |
| `email` | `VARCHAR2(100)` | UNIQUE |

### 4.3 `AUTHOR` – Author information

This table stores the details of people who have written books.

| Column | Data type | Rule |
|---|---|---|
| `author_id` | `NUMBER(6)` | Primary Key |
| `author_name` | `VARCHAR2(100)` | NOT NULL |
| `biography` | `VARCHAR2(500)` | Optional |

### 4.4 `USER_ROLE` – Types of users

The system uses roles to identify the type of access assigned to an account. Examples are Admin, Librarian and Member.

| Column | Data type | Rule |
|---|---|---|
| `role_id` | `NUMBER(4)` | Primary Key |
| `role_name` | `VARCHAR2(30)` | NOT NULL, UNIQUE |

### 4.5 `BOOK` – Main book details

This is the main catalogue table. It stores one record for each book title and refers to the relevant category and publisher.

| Column | Data type | Rule |
|---|---|---|
| `book_id` | `NUMBER(6)` | Primary Key |
| `isbn` | `VARCHAR2(20)` | NOT NULL, UNIQUE |
| `title` | `VARCHAR2(150)` | NOT NULL |
| `category_id` | `NUMBER(6)` | Foreign Key → `CATEGORY(category_id)` |
| `publisher_id` | `NUMBER(6)` | Foreign Key → `PUBLISHER(publisher_id)` |
| `price` | `NUMBER(8,2)` | CHECK (`price >= 0`) |
| `total_copies` | `NUMBER(4)` | CHECK (`total_copies >= 0`), DEFAULT 1 |
| `available_copies` | `NUMBER(4)` | CHECK (`available_copies >= 0`) |

The `total_copies` column represents the number of copies owned by the library. The `available_copies` column represents the copies currently available to borrow.

### 4.6 `BOOK_AUTHOR` – Connecting books and authors

A single foreign key cannot represent the many-to-many relationship between books and authors. This table stores the matching book and author IDs.

| Column | Data type | Rule |
|---|---|---|
| `book_id` | `NUMBER(6)` | Part of Composite Primary Key; Foreign Key → `BOOK(book_id)` |
| `author_id` | `NUMBER(6)` | Part of Composite Primary Key; Foreign Key → `AUTHOR(author_id)` |

The two columns together form the primary key: `(book_id, author_id)`. This means the same author cannot be linked to the same book more than once.

### 4.7 `LIB_USER` – Login accounts

This table stores the login details of users who access the system. Each account is assigned a role.

| Column | Data type | Rule |
|---|---|---|
| `user_id` | `NUMBER(6)` | Primary Key |
| `username` | `VARCHAR2(30)` | NOT NULL, UNIQUE |
| `password` | `VARCHAR2(100)` | NOT NULL |
| `role_id` | `NUMBER(4)` | Foreign Key → `USER_ROLE(role_id)` |
| `email` | `VARCHAR2(100)` | UNIQUE |
| `created_date` | `DATE` | DEFAULT `SYSDATE` |

**Security consideration:** In an actual application, a password should be stored as a secure hash rather than as readable plain text.

### 4.8 `MEMBER` – Library member details

This table stores the personal and membership information of people who borrow books.

| Column | Data type | Rule |
|---|---|---|
| `member_id` | `NUMBER(6)` | Primary Key |
| `member_name` | `VARCHAR2(100)` | NOT NULL |
| `dob` | `DATE` | Optional |
| `address` | `VARCHAR2(200)` | Optional |
| `phone` | `VARCHAR2(15)` | Optional |
| `email` | `VARCHAR2(100)` | NOT NULL, UNIQUE |
| `membership_date` | `DATE` | DEFAULT `SYSDATE` |
| `membership_type` | `VARCHAR2(20)` | CHECK (`membership_type` IN ('STUDENT', 'FACULTY')) |
| `user_id` | `NUMBER(6)` | Foreign Key → `LIB_USER(user_id)` |

The `user_id` column connects a member to a login account. It can be left empty when the member does not have an account. If each account must belong to no more than one member, `user_id` should also have a `UNIQUE` constraint.

### 4.9 `BOOK_ISSUE` – Book borrowing details

Whenever a member borrows a book, a new issue transaction is recorded. This table connects the member and book involved in that transaction.

| Column | Data type | Rule |
|---|---|---|
| `issue_id` | `NUMBER(8)` | Primary Key |
| `book_id` | `NUMBER(6)` | NOT NULL, Foreign Key → `BOOK(book_id)` |
| `member_id` | `NUMBER(6)` | NOT NULL, Foreign Key → `MEMBER(member_id)` |
| `issue_date` | `DATE` | NOT NULL, DEFAULT `SYSDATE` |
| `due_date` | `DATE` | NOT NULL |
| `status` | `VARCHAR2(15)` | CHECK (`status` IN ('ISSUED', 'RETURNED')), DEFAULT 'ISSUED' |

The `status` column indicates whether the book is still issued or has been returned.

### 4.10 `BOOK_RETURN` – Book return details

This table records the return of a book. It refers to the issue transaction instead of repeating the member and book details.

| Column | Data type | Rule |
|---|---|---|
| `return_id` | `NUMBER(8)` | Primary Key |
| `issue_id` | `NUMBER(8)` | NOT NULL, UNIQUE, Foreign Key → `BOOK_ISSUE(issue_id)` |
| `return_date` | `DATE` | NOT NULL, DEFAULT `SYSDATE` |

The `UNIQUE` rule on `issue_id` prevents more than one return record from being created for the same issue transaction.

### 4.11 `FINE` – Fine and payment details

This table is used when a returned book has a fine. It also records whether the fine has been paid.

| Column | Data type | Rule |
|---|---|---|
| `fine_id` | `NUMBER(8)` | Primary Key |
| `return_id` | `NUMBER(8)` | NOT NULL, UNIQUE, Foreign Key → `BOOK_RETURN(return_id)` |
| `fine_amount` | `NUMBER(6,2)` | CHECK (`fine_amount >= 0`), DEFAULT 0 |
| `payment_status` | `VARCHAR2(10)` | CHECK (`payment_status` IN ('PAID', 'UNPAID')), DEFAULT 'UNPAID' |
| `payment_date` | `DATE` | Optional |

The `return_id` column is unique, so a return can be connected to at most one fine record.

## 5. How the Tables are Connected

The relationships below show which table refers to another table. The foreign key is always stored in the child table.

| Parent table | Child table | Relationship | Foreign key in child |
|---|---|---|---|
| `CATEGORY` | `BOOK` | 1:N | `BOOK.category_id` |
| `PUBLISHER` | `BOOK` | 1:N | `BOOK.publisher_id` |
| `BOOK` | `BOOK_AUTHOR` | 1:N | `BOOK_AUTHOR.book_id` |
| `AUTHOR` | `BOOK_AUTHOR` | 1:N | `BOOK_AUTHOR.author_id` |
| `USER_ROLE` | `LIB_USER` | 1:N | `LIB_USER.role_id` |
| `LIB_USER` | `MEMBER` | 1:1, optional | `MEMBER.user_id` |
| `MEMBER` | `BOOK_ISSUE` | 1:N | `BOOK_ISSUE.member_id` |
| `BOOK` | `BOOK_ISSUE` | 1:N | `BOOK_ISSUE.book_id` |
| `BOOK_ISSUE` | `BOOK_RETURN` | 1:1, at most one return | `BOOK_RETURN.issue_id` |
| `BOOK_RETURN` | `FINE` | 1:1, optional | `FINE.return_id` |

### Understanding the relationships

- **Category and Book:** A category can be used by many books. Each book refers to one category.
- **Publisher and Book:** A publisher may publish several books. Each book refers to one publisher.
- **Book and Author:** Both sides can have multiple related records. The `BOOK_AUTHOR` table connects them.
- **User Role and Login:** One role can be assigned to many user accounts.
- **Login and Member:** A member may have an account, but the account link is optional.
- **Member and Issue:** A member can have several issue transactions over time.
- **Book and Issue:** The same book title can appear in many issue transactions over time.
- **Issue and Return:** An issue transaction may not have been returned yet. If it is returned, it has at most one return record.
- **Return and Fine:** A return may have a fine record or may have no fine.

### Example of a borrowing process

The table connections can be understood through one simple situation:

1. A member is registered in the `MEMBER` table.
2. The member borrows a book, so a record is added to `BOOK_ISSUE`.
3. The issue record contains the relevant `member_id` and `book_id`.
4. When the book is returned, its issue is referenced in `BOOK_RETURN`.
5. If the return is late, a fine can be recorded in `FINE`.

This process shows why the issue, return and fine details are stored in separate but connected tables.

## 6. Constraints Used in the Design

A constraint is a rule that controls the values entered into a table. Constraints help protect the database from incorrect or duplicate data.

| Constraint | Meaning | Example in this project |
|---|---|---|
| `PRIMARY KEY` | Identifies each row uniquely and does not allow NULL values. | `BOOK.book_id` |
| `FOREIGN KEY` | Makes a connection to a key in another table. | `BOOK_ISSUE.member_id` |
| `UNIQUE` | Does not allow duplicate values in the constrained column or column combination. | `BOOK.isbn` |
| `NOT NULL` | Requires a value to be entered. | `MEMBER.email` |
| `CHECK` | Allows only values that satisfy a condition. | `price >= 0` |
| `DEFAULT` | Uses a predefined value when a value is not supplied. | `issue_date DEFAULT SYSDATE` |
| Composite Primary Key | Uses more than one column together to identify a row. | `BOOK_AUTHOR(book_id, author_id)` |

### Oracle SQL examples

The following examples show how some of the constraints can be written in a table definition.

```sql
-- Primary key
book_id NUMBER(6) PRIMARY KEY

-- Required value
title VARCHAR2(150) NOT NULL

-- No duplicate ISBN
isbn VARCHAR2(20) UNIQUE

-- Price cannot be negative
price NUMBER(8,2) CHECK (price >= 0)

-- Use the current date when no date is supplied
created_date DATE DEFAULT SYSDATE

-- Reference the category table
category_id NUMBER(6),
CONSTRAINT fk_book_category
    FOREIGN KEY (category_id)
    REFERENCES CATEGORY(category_id)
```

These are short definition examples, not a complete table creation program.

## 7. Points to Remember

1. In a **1:N relationship**, the foreign key is placed in the table on the many side.
2. In an **M:N relationship**, a junction table is needed to connect the two tables.
3. A **composite primary key** is made from two or more columns.
4. A **foreign key** helps ensure that a child record refers to an existing parent record.
5. A **UNIQUE constraint** can be used with a foreign key to restrict the relationship to at most one matching child record.
6. Constraints are useful because they maintain the correctness and consistency of stored information.

## 8. Design Checks Before Creating the Tables

Some business rules need attention when the schema is implemented:

- To make the optional `LIB_USER`–`MEMBER` relationship one-to-one, add `UNIQUE` to `MEMBER.user_id`. Allowing NULL keeps the link optional.
- The design checks that both `total_copies` and `available_copies` are not negative. The additional rule `available_copies <= total_copies` may also be needed.
- The fine amount depends on whether the book was returned after its due date. This calculation needs application logic, a trigger or another suitable database mechanism.
- A foreign key checks that a referenced parent record exists. It does not automatically enforce every business rule of the library.

## 9. Work to Prepare for Week 4

The next stage is to create the tables using Oracle SQL DDL statements. Before writing the SQL, I would use this checklist:

- [ ] Identify all eleven tables.
- [ ] Mark the primary key in each table.
- [ ] Identify every foreign key and its referenced table.
- [ ] Check the 1:1, 1:N and M:N relationships.
- [ ] Review the `NOT NULL`, `UNIQUE`, `CHECK` and `DEFAULT` rules.
- [ ] Draw a relational diagram showing the connections between the tables.
- [ ] Use the diagram while writing the `CREATE TABLE` statements.

## 10. Final Summary

In Week 3, the Online Library Management System is organised into eleven related tables. Each table is designed for a particular type of information, such as books, authors, members, issue transactions, returns and fines.

Primary keys identify records, while foreign keys connect related tables. Constraints such as `NOT NULL`, `UNIQUE`, `CHECK` and `DEFAULT` help maintain valid data. The `BOOK_AUTHOR` table is especially important because it connects books and authors in a many-to-many relationship.

This relational schema is the design plan for creating the actual database in Oracle SQL during Week 4.

---

**Week 3 – Relational Database Schema Design**
