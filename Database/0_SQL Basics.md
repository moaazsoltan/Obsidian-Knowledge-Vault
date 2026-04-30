---
tags:
aliases:
created: 2026-02-21 20:40:32
modified: 2026-02-28 22:30:44
visit-later: true
parent:
uid:
---
# New tables and exploring

### Crate new tables
```cs
CREATE TABLE transactions  (
  id INTEGER,
  recipient_id INTEGER,
  sender_id INTEGER,
  note TEXT,
  amount INTEGER
);

PRAGMA TABLE_INFO(transactions);
```

### Altering tables
```cs
ALTER TABLE employees
RENAME TO contractors;

ALTER TABLE contractors
RENAME COLUMN salary TO invoice;


ALTER TABLE contractors
ADD COLUMN job_title TEXT;

ALTER TABLE contractors
DROP COLUMN is_manager;

ALTER TABLE transactions
ADD COLUMN was_successful BOOLEAN;

ALTER TABLE transactions
ADD COLUMN transaction_type TEXT;
```


# Migration
Any changes is essentially a migration. 
1.  Create a migration file where the column queries go.
2. Add new Columns. Deploy new Code. Remove Old Column.
3. Create new column. Copy data. Deploy new code.  Recopy the data from old to new. Run migration to remove old column
	1. Last resort is schedule some down time
## Up & Down migariton
- The **up** migration applies changes to move your schema forward.
- The **down** migration rolls those changes back to the previous state.
## Real World Migration Tools

In real-world projects, we don't run raw SQL migrations. We use tools that help:

- Track which migrations have been applied.
- Organize migrations in files.
- Apply and roll back safely.

## Popular Tools

|Tool|Language|Notes|
|---|---|---|
|Goose|Go|Native Go tool|
|Flyway|Java, etc.|Simple file-based|
|Liquibase|Java|More config-heavy|
|Alembic|Python|For SQLAlchemy|
|Prisma Migrate|Node.js|Works with Prisma ORM|

## Example Workflow With a Tool

_this will vary according to the tool you use_

1. Write migration files.

- `001_add_columns_to_transactions.up.sql`
- `001_add_columns_to_transactions.down.sql`

2. Apply them using a CLI:

```bash
migrate up
```

3. Your tool logs which migrations ran, and prevents duplicate migrations.

## Version Control for Your Schema

Migration files are committed like code. They travel with your project, so your teammates and [CI systems](https://en.wikipedia.org/wiki/Continuous_integration) always apply the same schema changes in the right order.


# SQL Data Types

SQL as a language can support many different data types. However, the datatypes that _your database management system ([DBMS](https://en.wikipedia.org/wiki/Database#:~:text=A%20database%20management%20system%20\(DBMS\)))_ supports will vary depending on the specific database you're using.

SQLite only supports the most _basic_ types, and we're using SQLite in this course!

## SQLite Data Types

Let's go over the [data types supported by SQLite:](https://www.sqlite.org/datatype3.html) and how they are stored.

1. `NULL` - Null value.
2. `INTEGER` - A signed integer stored in 0,1,2,3,4,6, or 8 bytes.
3. `REAL` - Floating point value stored as a 64-bit [IEEE floating point number](https://en.wikipedia.org/wiki/IEEE_754).
4. `TEXT` - Text string stored using database encoding such as [UTF-8](https://en.wikipedia.org/wiki/UTF-8)
5. `BLOB` - Short for [Binary large object](https://en.wikipedia.org/wiki/Object_storage) and typically used for images, audio or other multimedia.
6. `BOOLEAN` - Boolean values are written in SQLite queries as `true` or `false`, but are recorded as `1` or `0`.

## Boolean Values

It's important to note - SQLite does not have a separate `BOOLEAN` storage class. Instead, boolean values are stored as integers:

- `0` = `false`
- `1` = `true`

_It's not actually all that weird, boolean values are just binary bits after all!_


# Constraints

A `constraint` is a rule we create on a database that _enforces_ some specific behavior. For example, setting a `NOT NULL` constraint on a column ensures that the column will not accept `NULL` values.

If we try to insert a `NULL` value into a column with the `NOT NULL` constraint, the insert will fail with an error message. Constraints are extremely useful when we need to _ensure_ that certain kinds of data exist within our database.

## Defining a NOT NULL Constraint

The `NOT NULL` constraint can be added directly to the `CREATE TABLE` statement.

```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER NOT NULL,
  country_code TEXT NOT NULL,
  username  TEXT NOT NULL,
  password TEXT NOT NULL,
  is_admin BOOLEAN
);
```

## SQLite Limitation

In other dialects of SQL you can `ADD CONSTRAINT` within an `ALTER TABLE` statement. SQLite does _not_ support this feature so when we create our tables we need to make sure we specify all the constraints we want! Here's a [list of SQL Features](https://www.sqlite.org/omitted.html) SQLite does not implement in case you're curious.

# Primary Keys

A _key_ defines and protects relationships between tables. A [`primary key`](https://en.wikipedia.org/wiki/Primary_key) is a special column that uniquely identifies records within a table. Each table can have one, and only one primary key.

## Your Primary Key Will Almost Always Be the “id” Column

It's _very_ common to have a column named `id` on each table in a database, and that `id` is the primary key for that table. No two rows in that table can share an `id`.

A `PRIMARY KEY` constraint can be explicitly specified on a column to ensure uniqueness, rejecting any inserts where you attempt to create a duplicate ID.

# Foreign Keys

Foreign keys are what make relational databases relational! Foreign keys define the relationships _between_ tables. Simply put, a `FOREIGN KEY` is a field in one table that references another table's `PRIMARY KEY`.
## Creating a Foreign Key in SQLite

Creating a `FOREIGN KEY` in SQLite happens at table creation! After we define the table fields and constraints we add a named `CONSTRAINT` where we define the `FOREIGN KEY` column and its `REFERENCES`.

Here's an example:

```sql
CREATE TABLE departments (
    id INTEGER PRIMARY KEY,
    department_name TEXT NOT NULL
);

CREATE TABLE employees (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    department_id INTEGER,
    CONSTRAINT fk_departments
    FOREIGN KEY (department_id)
    REFERENCES departments(id)
);
```

In this example, an `employee` has a `department_id`. The `department_id` must be the same as the `id` field of a record from the `departments` table. `fk_departments` is the specified name of the [constraint](https://www.sqlite.org/lang_createtable.html#constraint_enforcement).

1. `CONSTRAINT fk_departments`: create a constraint called `fk_departments`
2. `FOREIGN KEY (department_id)`: make this constraint a foreign key assigned to the `department_id` field
3. `REFERENCES departments(id)`: link the foreign field `id` from the `departments` table

## Example
```sql
PRAGMA foreign_keys = ON;

CREATE table countries(code TEXT PRIMARY KEY, name TEXT);

CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER,
  country_code TEXT NOT NULL,
  username TEXT ,
  password TEXT,
  is_admin BOOLEAN,
  FOREIGN KEY (country_code)
  REFERENCES countries(code)
);

INSERT INTO countries (
  code,
  name
) VALUES (
  'US',
  'United States of America'
);

INSERT INTO countries (
  code,
  name
) VALUES (
  'IN',
  'India'
);
```





# Schema

We've used the word _schema_ a few times now, let's talk about what that word means. A database's [schema](https://www.ibm.com/think/topics/database-schema) describes how data is organized within it.
Data types, table names, field names, constraints, and the relationships between all of those entities are part of a database's _schema_.


# Relational Databases

We have been using the term _relational_ quite a bit, it's time we actually go over what that means! A _relational_ database is a type of database that stores data so that it can be easily related to other data. For example, a `user` can have many `tweets`. There's a relationship between a `user` and their `tweet`.

In a relational database:

1. Data is typically represented in "tables".
2. Each table has "columns" or "fields" that hold attributes related to the record.
3. Each row or entry in the table is called a [record](https://en.wikipedia.org/wiki/Record_\(computer_science\)).
4. Typically, each record has a unique `Id` called the [primary key](https://en.wikipedia.org/wiki/Primary_key).

# Relational vs. Non-Relational Databases

The big difference between relational and non-relational databases is that non-relational databases _nest_ their data. Instead of keeping records on separate tables, they store records _within other records_.

To over-simplify it, you can think of non-relational databases as giant JSON blobs. If a user can have multiple courses, you might just add all the courses to the user record.

```json
{
  "users": [
    {
      "id": 0,
      "name": "Elon",
      "courses": [
        {
          "name": "Biology",
          "id": 0
        },
        {
          "name": "Biology",
          "id": 0
        }
      ]
    }
  ]
}
```


![[Obsidian_Management/attachments/Pasted image 20260221232806.png|750]]


# CRUD
CRUD is an acronym that stands for `CREATE`, `READ`, `UPDATE`, and `DELETE`. These four operations are the bread and butter of nearly every database you will create.

##HTTP and CRUD
The CRUD operations correlate nicely with the HTTP methods we learned in the [Learn HTTP Clients](https://www.boot.dev/courses/learn-http-clients-golang) course.
- `HTTP POST` - `CREATE`
- `HTTP GET` - `READ`
- `HTTP PUT` - `UPDATE`
- `HTTP DELETE` - `DELETE`

# Deletes and Data backups
## Strategy 1 - Backups

If you're using a cloud-service like GCP's [Cloud SQL](https://cloud.google.com/sql) or AWS's [RDS](https://aws.amazon.com/rds/) you should _always_ turn on automated backups. They take an automatic snapshot of your entire database on some interval, and keep it around for some length of time.
For example, the Boot.dev database has a backup snapshot taken daily and we retain those backups for 30 days. If I ever accidentally run a query that deletes valuable data, I can restore it from the backup.
**You should have a backup strategy for production databases.** TEST BACKUPs.
## Strategy 2 - Soft Deletes

A "soft delete" is when you don't _actually_ delete data from your database, but instead just "mark" the data as deleted. For example, you might set a `deleted_at` date on the row you want to delete. Then, in your queries you ignore anything that has a `deleted_at` date set. The idea is that this allows your application to behave as if it's deleting data, but you can always go back and restore any data that's been removed.
You should probably only soft-delete if you have a specific reason to do so. Automated backups should be "good enough" for most applications that are just interested in protecting against developer mistakes.
## Append only log / database
Doesn't allow deletes only appends.


# Object-Relational Mapping (ORMs)

An [Object-Relational Mapping](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping) or an _ORM_ for short, is a tool that allows you to perform CRUD operations on a database using a traditional programming language. These typically come in the form of a library or framework that you would use in your backend code.

The primary benefit an ORM provides is that it maps your database records to in-memory objects. For example, in Go we might have a struct that we use in our code:

```go
type User struct {
    ID int
    Name string
    IsAdmin bool
}
```

This struct definition conveniently represents a database table called `users`, and an _instance_ of the struct represents a row in the table.

## Example: Using an ORM

Using an ORM we might be able to write simple code like this:

```go
user := User{
    ID: 10,
    Name: "Lane",
    IsAdmin: false,
}

// generates a SQL statement and runs it,
// creating a new record in the users table
db.Create(user)
```
## Example: Using Straight SQL

Using straight SQL we typically need to write more code and handle things a bit more manually:

```go
user := User{
    ID: 10,
    Name: "Lane",
    IsAdmin: false,
}

db.Exec("INSERT INTO users (id, name, is_admin) VALUES (?, ?, ?);",
    user.ID, user.Name, user.IsAdmin)
```

## Should You Use an ORM?

That depends! An ORM typically _trades control for simplicity_.
Using straight SQL you can take full advantage of the power of the SQL language. Using an ORM, you're limited by whatever functionality the ORM has. If you run into issues with a specific query, it can be harder to debug with an ORM because you have to dig through the framework's code and documentation to figure out how the underlying queries are being generated.
I recommend doing projects _both ways_ so that you can learn about the tradeoffs. At the end of the day, when you're working on a team of developers it will be a team decision.

# As Clause in SQL

Sometimes we need to structure the data we return from our queries in a specific way. An `AS` clause allows us to "alias" a piece of data in our query. The alias only exists for the duration of the query.
## As Keyword

The following queries return the same data:

```sql
SELECT employee_id AS id, employee_name AS name
FROM employees;
```

```sql
SELECT employee_id, employee_name
FROM employees;
```

The difference is that the results from the aliased query would have column names `id` and `name` instead of `employee_id` and `employee_name`.

Throughout the course, only use aliases when requested.


# SQL Functions

SQL is a programming language and like nearly all programming languages, it supports functions. We can use functions and aliases to _calculate_ new columns in a query. This is similar to how you might use formulas in Excel.

A calculated column is a new column that doesn't exist in the original table but is created on the fly when you run a query.

## The IIF Function

In SQLite, the `IIF` function works like a [ternary](https://book.pythontips.com/en/latest/ternary_operators.html). For example,

```sql
IIF(carA > carB, 'Car a is bigger', 'Car b is bigger')
```

If `carA` is greater than `carB`, this statement evaluates to the string `'Car a is bigger'`. Otherwise, it evaluates to `'Car b is bigger'`.

Here's how we can use `IIF()` and a `directive` alias to add a new calculated column to our result set:

```sql
SELECT quantity,
    IIF(quantity < 10, 'Order more', 'In Stock') AS directive
    FROM products;
```

# Queries
```sql
SELECT *,
IIF(was_successful = false, 'Perform an audit', 'No action required') AS audit
from transactions;


SELECT COUNT(*) AS junior_count
FROM users
WHERE (country_code = 'CA' or country_code = 'US') AND age < 18;

SELECT name, age, country_code FROM users
WHERE country_code IN ('US', 'CA', 'MX');
```
## Like
```sql
SELECT * FROM products
WHERE product_name LIKE 'banana%';

SELECT * FROM products
WHERE product_name LIKE '%banana';

SELECT * FROM products
WHERE product_name LIKE '%banana%';
```

## Underscore Operator

As discussed, the `%` wildcard operator matches zero or more characters. Meanwhile, the `_` wildcard operator only matches a _single_ character.

```sql
SELECT * FROM products
    WHERE product_name LIKE '_oot';
```

The query above matches products like:
- boot
- root
- foot

```sql
SELECT * FROM products
    WHERE product_name LIKE '__oot';
```

The query above matches products like:
- shoot
- groot
```sql
SELECT * from users
    WHERE name LIKE 'or_%';
    
SELECT * from users
WHERE name LIKE '__ing';

SELECT *,
IIF(country_code = 'CA' OR age > 55, 10, 0) AS discount_percent
FROM users;
```


# Aggregations

An "aggregation" is a _single_ value that's derived by combining _several_ other values. We performed an aggregation earlier when we used the `COUNT` statement to count the number of records in a table.

## Why Aggregations?

Data stored in a database should generally be stored [raw](https://wagslane.dev/posts/keep-your-data-raw-at-rest/). When we need to calculate some additional data from the raw data, we can use an _aggregation_.

Take the following `COUNT` aggregation as an example:

```sql
SELECT COUNT(*)
FROM products
WHERE quantity = 0;
```

This query returns the number of products that have a `quantity` of `0`. We _could_ store a count of the products in a separate database table, and increment/decrement it whenever we make changes to the `products` table - but that would be _redundant_.

It's _much simpler_ to store the products in a single place (we call this a [single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth)) and run an aggregation when we need to derive additional information from the raw data.
```cs
SELECT  user_id, SUM(amount) AS balance
from transactions
WHERE was_successful = true
GROUP BY user_id
```


# Sub Queries
```sql
SELECT * from transactions 
	  WHERE user_id IN (SELECT id FROM users WHERE name LIKE '%David%');
```

# Table Relationships

Relational databases are powerful because of the relationships between the tables. These relationships help us to keep our databases clean and efficient. A relationship between tables assumes that one of these tables has a `foreign key` that references the `primary key` of another table.

Click to hide video

## Types of Relationships
There are 3 primary types of relationships in a relational database:
1. One-to-one
2. One-to-many
3. Many-to-many
![Video](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/u4i6XdL-763x340.png)
# One-to-one

A `one-to-one` relationship most often manifests as a field or set of fields on a row in a table. For example, a `user` will have exactly one `password`.

Settings fields might be another example of a one-to-one relationship. A user will have exactly one `email_preference` and exactly one `birthday`.


## One to Many

When talking about the relationships between _tables_, a one-to-many relationship is probably the most commonly used relationship.

A one-to-many relationship occurs when a single record in one table is related to potentially many records in another table.

The one->many relation only goes **one way**; a record in the second table can **not** be related to multiple records in the first table!

## Examples of One-to-Many Relationships

- A `customers` table and an `orders` table. Each customer has `0`, `1`, or many orders that they've placed.
- A `users` table and a `transactions` table. Each `user` has `0`, `1`, or many transactions that they've taken part in.

```sql
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);

CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    amount INTEGER NOT NULL,
    customer_id INTEGER,
    CONSTRAINT fk_customers
    FOREIGN KEY (customer_id)
    REFERENCES customers(id)
);
```

# Many to Many

A many-to-many relationship occurs when multiple records in one table can be related to multiple records in another table.

## Examples of Many-To-Many Relationships

- A `products` table and a `suppliers` table - Products may have `0` to many suppliers, and suppliers can supply `0` to many products.
- A `classes` table and a `students` table - Students can take potentially many classes and classes can have many students enrolled.

## Joining Table

Joining tables help define many-to-many relationships between data in a database. As an example when defining the relationship above between products and suppliers, we would define a joining table called `products_suppliers` that contains the primary keys from the tables to be joined.

Then, when we want to see if a supplier supplies a specific product, we can look in the joining table to see if the ids share a row.

## Unique Constraint Across 2 Fields

When enforcing specific schema constraints we may need to enforce the `UNIQUE` constraint across two different fields.

```sql
CREATE TABLE product_suppliers (
  product_id INTEGER,
  supplier_id INTEGER,
  UNIQUE(product_id, supplier_id),
  FOREIGN KEY (product_id) REFERENCES products (id),
  FOREIGN KEY (supplier_id) REFERENCES suppliers (id)
);
```

This lets multiple rows share the same `product_id` **or** `supplier_id`, but it prevents any two rows from having both the same `product_id` **and** `supplier_id`.

# Many to Many

A many-to-many relationship occurs when multiple records in one table can be related to multiple records in another table.

## Examples of Many-To-Many Relationships

- A `products` table and a `suppliers` table - Products may have `0` to many suppliers, and suppliers can supply `0` to many products.
- A `classes` table and a `students` table - Students can take potentially many classes and classes can have many students enrolled.

## Joining Table

Joining tables help define many-to-many relationships between data in a database. As an example when defining the relationship above between products and suppliers, we would define a joining table called `products_suppliers` that contains the primary keys from the tables to be joined.

Then, when we want to see if a supplier supplies a specific product, we can look in the joining table to see if the ids share a row.

## Unique Constraint Across 2 Fields

When enforcing specific schema constraints we may need to enforce the `UNIQUE` constraint across two different fields.

```sql
CREATE TABLE product_suppliers (
  product_id INTEGER,
  supplier_id INTEGER,
  UNIQUE(product_id, supplier_id),
  FOREIGN KEY (product_id) REFERENCES products (id),
  FOREIGN KEY (supplier_id) REFERENCES suppliers (id)
);
```

This lets multiple rows share the same `product_id` **or** `supplier_id`, but it prevents any two rows from having both the same `product_id` **and** `supplier_id`.


```sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL,
  age INTEGER NOT NULL,
  username TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  is_admin BOOLEAN
);

CREATE TABLE countries (
  id INTEGER PRIMARY KEY,
  country_code TEXT,
  name TEXT
);

CREATE TABLE users_countries (
  user_id,
  country_id,
  UNIQUE(user_id, country_id),
  FOREIGN KEY (user_id) REFERENCES users (id),
  FOREIGN KEY (user_id) REFERENCES users (id)
);
```

# Database Normalization

Database normalization is a method for structuring your database schema in a way that helps:

- Improve data integrity
- Reduce data redundancy

Click to hide video

## What Is Data Integrity?

"Data integrity" refers to the accuracy and consistency of data. For example, if a user's _age_ is stored in a database, rather than their _birthday_, that data becomes incorrect automatically with the passage of time.

It would be better to _store_ a birthday and _calculate_ the age as needed.

## What Is Data Redundancy?

"Data redundancy" occurs when the same piece of data is stored in multiple places. For example: saving the same file multiple times to different hard drives.

Data redundancy can be problematic, especially when data in one place is changed such that the data is no longer consistent across all copies of that data.
## Normal Forms
### 1NF
- No duplicate rows
- No nested tables 

### 2NF
all rules in 1NF AND
- All columns must be primary key dependent so if a column is dependent on a non-primary key column then that relationship put be put in  a separate table. 
	- All columns that are not part of the primary key must be dependent  on the entire primary key, not just part of it

### 3NF
- All columns not in th eprimary key must be dependent only on the primary key
	- Broken if a column not in th eprimary key depends on another column not in the primary key

### Boyce-Codd NF
A column that is part of the primary key may not be dependent on a column that is not part of the primary key

> [!NOTE] Real dev
> NORMALISE YOUR DATA AS MUCH AS POSSIBLE. Add unique primary columns


# Normal Forms

The creator of "database normalization", [Edgar F. Codd](https://en.wikipedia.org/wiki/Edgar_F._Codd) described different "normal forms" a database can adhere to. We'll talk about the most common ones.

- First normal form (1NF)
- Second normal form (2NF)
- Third normal form (3NF)
- Boyce-Codd normal form (BCNF)

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/CpDOeej-300x275.png)

In short, 1st normal form is the _least_ "normalized" form, and Boyce-Codd is the _most_ "normalized" form.

The more normalized a database, the better its data integrity, and the less duplicate data you'll have.

## In the Context of Normal Forms, “Primary Key” Means Something a Bit Different

In the context of database normalization, we're going to use the term "primary key" slightly differently. When we're talking about SQLite, a "primary key" is a single column that uniquely identifies a row.

When we're talking more generally about data normalization, the term "primary key" means the _collection_ of columns that uniquely identify a row. That _can be_ a single column, but it can actually be any number of columns that form a [composite key](https://en.wikipedia.org/wiki/Composite_key). A primary key is the minimum number of columns needed to uniquely identify a row in a table.

If you think back to the many-to-many joining table `product_suppliers`, that table's "primary key" was actually a _combination_ of the 2 ids, `product_id` and `supplier_id`:

```sql
CREATE TABLE product_suppliers (
    product_id INTEGER,
    supplier_id INTEGER,
    UNIQUE(product_id, supplier_id)
);
```


# 1st Normal Form (1NF)

To be compliant with [first normal form](https://en.wikipedia.org/wiki/First_normal_form), a database table simply needs to follow 2 rules:

- It must have a unique primary key.
- A cell can't have a nested table as its value (depending on the database you're using, this may not even be _possible_)

## Example of NOT 1st Normal Form

|name|age|email|
|---|---|---|
|Lane|27|lane@boot.dev|
|Lane|27|lane@boot.dev|
|Allan|27|allan@boot.dev|

This table does _not_ adhere to 1NF. It has two identical rows, so there isn't a unique primary key for each row.

## Example of 1st Normal Form

The simplest way (but not the only way) to get into first normal form is to add a unique `id` column.

|id|name|age|email|
|---|---|---|---|
|1|Lane|27|lane@boot.dev|
|2|Lane|27|lane@boot.dev|
|3|Allan|27|allan@boot.dev|

It's worth noting that if you create a "primary key" by ensuring that two columns are always "unique together" that works too.

## You Should _Almost_ Never Design a Table That Doesn't Adhere to 1NF

First normal form is simply _a good idea_. I've _never_ built a database schema where each table isn't _at least_ in first normal form.


# 2nd Normal Form (2NF)

A table in [second normal form](https://en.wikipedia.org/wiki/Second_normal_form) follows all the rules of 1st normal form, and one _additional_ rule which only applies to composite primary keys:

- All columns that are _not_ part of the primary key are dependent on the _entire_ primary key, and not just one of the columns _in_ the primary key.

## Example of 1st NF, but Not 2nd NF

In this table, the primary key is a combination of `first_name` + `last_name`.

|first_name|last_name|first_initial|
|---|---|---|
|Lane|Wagner|l|
|Lane|Small|l|
|Allan|Wagner|a|

This table does _not_ adhere to 2NF. The `first_initial` column is _entirely_ dependent on the `first_name` column, rendering it _redundant_.

## Example of 2nd Normal Form

One way to convert the table above to 2NF is to add a new table that maps a `first_name` directly to its `first_initial`. This removes any duplicates!

|first_name|last_name|
|---|---|
|Lane|Wagner|
|Lane|Small|
|Allan|Wagner|

|first_name|first_initial|
|---|---|
|Lane|l|
|Allan|a|

## 2NF Is _Usually_ a Good Idea

You should probably _default_ to keeping your tables in second normal form. That said, there are good reasons to deviate from it, particularly for _performance_ reasons. The reason being that when you have to query a second table to get additional data it can take a bit longer.

My rule of thumb is:  
Optimize for data integrity and data de-duplication _first_. If you have speed issues, de-normalize accordingly.


# 3rd Normal Form (3NF)

A table in [3rd normal form](https://en.wikipedia.org/wiki/Third_normal_form) follows all the rules of 2nd normal form, and one _additional_ rule:

- All columns that aren't part of the primary key are dependent _solely_ on the primary key.

Notice that this is only _slightly_ different from second normal form. In second normal form we can't have a column completely dependent on only _part_ of the primary key, and in third normal form we can't have a column that is entirely dependent on _anything_ that isn't the primary key.

## Example of 2nd NF, but Not 3rd NF

In this table, the primary key is simply the `id` column.

|id|name|first_initial|email|
|---|---|---|---|
|1|Lane|l|lane.works@example.com|
|2|Breanna|b|breanna@example.com|
|3|Lane|l|lane.right@example.com|

This table _is_ in 2nd normal form because `first_initial` is _not_ dependent on a part of the primary key. However, because it _is_ dependent on the `name` column, it doesn't adhere to 3rd normal form.

## Example of 3rd Normal Form

The way to convert the table above to 3NF is to add a new table that maps a `name` directly to its `first_initial`. Notice how similar this solution is to 2NF.

|id|name|email|
|---|---|---|
|1|Lane|lane.works@example.com|
|2|Breanna|breanna@example.com|
|3|Lane|lane.right@example.com|

|name|first_initial|
|---|---|
|Lane|l|
|Breanna|b|

## 3NF Is _Usually_ a Good Idea

The same exact rule of thumb applies to the second and third normal forms.

Optimize for data integrity and data de-duplication _first_ by adhering to 3NF. If you have speed issues, de-normalize accordingly.

## Assignment

This rollout of business accounts is really causing some headaches for our development team. The `companies` table has been a disaster. Our database architect pointed out that the idea behind the `size` field is _redundant_. If a company has more than `100` employees, we consider it "large", otherwise we consider it "small". That's something we can _calculate_ from the `num_employees` field, rather than storing it separately.

1. Remove the `size` column from the `companies` table by modifying the `CREATE TABLE` statement.
2. Change the `SELECT` statement to _calculate_ a `size` field in the result set that works the same way. Return the other fields as normal.

# Boyce-Codd Normal Form (BCNF)

A table in [Boyce-Codd normal form](https://en.wikipedia.org/wiki/Boyce%E2%80%93Codd_normal_form) (created by [Raymond F Boyce](https://en.wikipedia.org/wiki/Raymond_F._Boyce) and [Edgar F Codd](https://en.wikipedia.org/wiki/Edgar_F._Codd)) follows all the rules of 3rd normal form, plus one _additional_ rule:

- A column that's part of a primary key can _not_ be entirely dependent on a column that's _not_ part of that primary key.

This only comes into play when there are multiple possible primary key combinations that overlap. Another name for this is "overlapping candidate keys".

Only in rare cases does a table in third normal form _not_ meet the requirements of Boyce-Codd normal form!

## Example of 3rd NF, but Not Boyce-Codd NF

|release_year|release_date|sales|name|
|---|---|---|---|
|2001|2001-01-02|100|Kiss me tender|
|2001|2001-02-04|200|Bloody Mary|
|2002|2002-04-14|100|I wanna be them|
|2002|2002-06-24|200|He got me|

The interesting thing here is that there are 3 possible primary keys:

- `release_year` + `sales`
- `release_date`
- `name`

This means that by definition this table _is_ in 2nd and 3rd normal form because those forms only restrict how dependent a column that is _not_ part of a primary key can be.

This table is _not_ in Boyce-Codd's normal form because `release_year` is entirely dependent on `release_date`.

## Example of Boyce-Codd Normal Form

The easiest way to fix the table in our example is to simply remove the duplicate data from `release_date`. Let's make that column `release_day_and_month`.

|release_year|release_day_and_month|sales|name|
|---|---|---|---|
|2001|01-02|100|Kiss me tender|
|2001|02-04|200|Bloody Mary|
|2002|04-14|100|I wanna be them|
|2002|06-24|200|He got me|

## BCNF Is _Usually_ a Good Idea

The same exact rule of thumb applies to the 2nd, 3rd and Boyce-Codd normal forms. That said, it's unlikely you'll see BCNF-specific issues in practice.

> Optimize for data integrity and data de-duplication _first_ by adhering to Boyce-Codd normal form. If you have speed issues, de-normalize accordingly.

# Normalization Review

In my opinion, the _exact_ definitions of 1st, 2nd, 3rd and Boyce-Codd normal forms simply are _not all that important_ in your work as a back-end developer.

However, what _is important_ is to understand the basic principles of data integrity and data redundancy that the normal forms teach us. Let's go over some rules of thumb that you should commit to memory - they'll serve you well when you design databases and even just in coding interviews.

## Rules of Thumb for Database Design

1. Every table should always have a unique identifier (primary key)
2. 90% of the time, that unique identifier will be a single column named `id`
3. Avoid duplicate data
4. Avoid storing data that is completely dependent on other data. Instead, compute it on the fly when you need it.
5. Keep your schema as simple as you can. Optimize for a _normalized_ database first. Only denormalize for speed's sake when you start to run into performance problems.


# Joins

Joins are one of the most important features that SQL offers. Joins allow us to make use of the relationships we have set up between our tables. In short, joins allow us to query multiple tables at the _same time._

## Inner Join

The simplest and most common type of join in SQL is the `INNER JOIN`. By default, a `JOIN` command is an `INNER JOIN`. An `INNER JOIN` returns all of the records in `table_a` that have matching records in `table_b` as demonstrated by the following Venn diagram.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/DS7U62Q-689x400.png)

## On

To perform a table join, we need to tell the database how to "match up" the rows from each table. The `ON` clause specifies the columns from each table that should be compared.

When the same column name exists in both tables, we have to **specify which table each column comes from** using the table name (or an alias) followed by a dot `.` before the column name.

```sql
SELECT *
FROM employees
INNER JOIN departments
ON employees.department_id = departments.id;
```

In this query:

- `employees.department_id` refers to the `department_id` column from the `employees` table.
- `departments.id` refers to the `id` column from the `departments` table.

The `ON` clause ensures that rows are matched based on these columns, creating a relationship between the two tables.

The query above returns _all_ the fields from _both_ tables. The `INNER` keyword only affects the number of _rows_ returned, not the number of _columns_. The `INNER JOIN` filters rows based on matching `department_id` and `id`, while the `SELECT *` ensures all columns from both tables are included.

## Why Is This Important?

In many databases, different tables might share the same column names, such as `id`. If you don't specify the table name (or alias) for a column, the database won't know which column to use for the join. For example, writing `ON id = id` won't work because the database can't distinguish between the `id` columns in each table.


```sql
SELECT users.name, users.age, countries.name AS country_name
FROM users
INNER JOIN countries ON countries.country_code = users.country_code
ORDER BY country_name ASC;
```


# Left Join

A `LEFT JOIN` will return every record from `table_a` regardless of whether or not any of those records have a match in `table_b`. A left join will _also_ return any matching records from `table_b`. Here is a Venn diagram to help visualize the effect of a `LEFT JOIN`.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/JoZYX5L-679x400.png)

A small trick you can do to make writing the SQL query easier is define an [alias](https://en.wikipedia.org/wiki/Alias_\(SQL\)) for each table. Here's an example:

```sql
SELECT e.name, d.name
FROM employees e
LEFT JOIN departments d
ON e.department_id = d.id;
```

Notice the simple alias declarations `e` and `d` for `employees` and `departments` respectively.

Some developers do this to make their queries less verbose. That said, I personally _hate it_ because single-letter variables are harder to grok, so don't use them in this course.

```sql
SELECT users.name AS name,
COALESCE(SUM(transactions.amount), 0) AS sum,
COUNT(transactions.id) AS count
FROM users
LEFT JOIN transactions 
ON transactions.user_id = users.id
GROUP BY users.id
ORDER BY sum DESC;
```

# Right Join

A `RIGHT JOIN` is, as you may expect, the opposite of a `LEFT JOIN`. It returns all records from `table_b` regardless of matches, and all matching records between the two tables.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/Cy2v9q5-679x400.png)

A `RIGHT JOIN` is just a `LEFT JOIN` with the order of the tables switched, so in most cases `LEFT JOIN` is preferred for readability.

# Inner Join

## Users

|id|name|age|country_code|username|password|is_admin|
|---|---|---|---|---|---|---|
|1|David|34|US|DavidDev|insertPractice|0|
|2|Samantha|29|BR|Sammy93|addingRecords!|0|
|3|John|39|CA|Jjdev21|welovebootdev|0|
|4|Ram|42|IN|Ram11c|thisSQLcourserocks|0|
|5|Hunter|30|US|Hdev92|backendDev|0|
|6|Allan|27|US|Alires|iLoveB00tdev|1|
|7|Al|39|JP|quickCoder|snake_case|0|

## Transactions

|id|user_id|recipient_id|sender_id|amount|
|---|---|---|---|---|
|1|1||4|10.5|
|2|3|10||9.56|
|3|1||2|256.21|
|4|10|2||50|

## Result

|id|name|age|country_code|username|password|is_admin|id|user_id|recipient_id|sender_id|amount|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1|David|34|US|DavidDev|insertPractice|0|1|1||4|10.5|
|3|John|39|CA|Jjdev21|welovebootdev|0|2|3|10||9.56|
|1|David|34|US|DavidDev|insertPractice|0|3|1||2|256.21|

## Query

```sql
SELECT *
FROM users
INNER JOIN transactions
ON users.id = transactions.user_id;
```


# LEFT JOIN

## Users

|id|name|age|country_code|username|password|is_admin|
|---|---|---|---|---|---|---|
|1|David|34|US|DavidDev|insertPractice|0|
|2|Samantha|29|BR|Sammy93|addingRecords!|0|
|3|John|39|CA|Jjdev21|welovebootdev|0|
|4|Ram|42|IN|Ram11c|thisSQLcourserocks|0|
|5|Hunter|30|US|Hdev92|backendDev|0|
|6|Allan|27|US|Alires|iLoveB00tdev|1|
|7|Al|39|JP|quickCoder|snake_case|0|

## Transactions

|id|user_id|recipient_id|sender_id|amount|
|---|---|---|---|---|
|1|1||4|10.5|
|2|3|10||9.56|
|3|1||2|256.21|
|4|10|2||50|

## Result

|id|name|age|country_code|username|password|is_admin|id|user_id|recipient_id|sender_id|amount|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1|David|34|US|DavidDev|insertPractice|0|3|1||2|256.21|
|1|David|34|US|DavidDev|insertPractice|0|1|1||4|10.5|
|2|Samantha|29|BR|Sammy93|addingRecords!|0||||||
|3|John|39|CA|Jjdev21|welovebootdev|0|2|3|10||9.56|
|4|Ram|42|IN|Ram11c|thisSQLcourserocks|0||||||
|5|Hunter|30|US|Hdev92|backendDev|0||||||
|6|Allan|27|US|Alires|iLoveB00tdev|1||||||
|7|Al|39|JP|quickCoder|snake_case|0||||||

## Query

```sql
SELECT *
FROM users
________ transactions
ON users.id = transactions.user_id;
```



# RIGHT JOIN

## Users

|id|name|age|country_code|username|password|is_admin|
|---|---|---|---|---|---|---|
|1|David|34|US|DavidDev|insertPractice|0|
|2|Samantha|29|BR|Sammy93|addingRecords!|0|
|3|John|39|CA|Jjdev21|welovebootdev|0|
|4|Ram|42|IN|Ram11c|thisSQLcourserocks|0|
|5|Hunter|30|US|Hdev92|backendDev|0|
|6|Allan|27|US|Alires|iLoveB00tdev|1|
|7|Al|39|JP|quickCoder|snake_case|0|

## Transactions

|id|user_id|recipient_id|sender_id|amount|
|---|---|---|---|---|
|1|1||4|10.5|
|2|3|10||9.56|
|3|1||2|256.21|
|4|10|2||50|

## Result

|id|name|age|country_code|username|password|is_admin|id|user_id|recipient_id|sender_id|amount|
|---|---|---|---|---|---|---|---|---|---|---|---|
|1|David|34|US|DavidDev|insertPractice|0|1|1||4|10.5|
|3|John|39|CA|Jjdev21|welovebootdev|0|2|3|10||9.56|
|1|David|34|US|DavidDev|insertPractice|0|3|1||2|256.21|
||||||||4|10|2||50|

## Query

```sql
SELECT *
FROM users
________ transactions
ON users.id = transactions.user_id;
```


## More complex Queries
```sql
SELECT users.id, users.name, users.age, users.username, countries.name AS country_name,
SUM(transactions.amount) AS balance
FROM users
INNER JOIN countries ON users.country_code = countries.country_code
INNER JOIN transactions ON users.id = transactions.user_id
WHERE users.id = 6 AND transactions.was_successful = true
GROUP BY users.id;



SELECT users.name, users.username, COUNT(support_tickets.id)  AS support_ticket_count
FROM users
INNER join support_tickets ON users.id = support_tickets.user_id
WHERE support_tickets.issue_type <> 'Account Access'
GROUP BY users.id
HAVING COUNT(support_tickets.id) > 1
ORDER BY support_ticket_count DESC;
```


## Views
### What a view is (simple)

- A table stores data rows on disk.
- A view usually stores only the SQL definition (the SELECT ... statement).
- When you query the view, the DBMS runs the underlying SELECT (or rewrites your query as if you pasted that SELECT in).
```sql
CREATE VIEW ActiveStudents AS  
SELECT id, name  
FROM Students  
WHERE status = 'active';

-- Folded
SELECT name  
FROM ActiveStudents  
WHERE id < 100;

-- Unfolded / Expand the view
SELECT name  
FROM Students  
WHERE status = 'active' AND id < 100;
```