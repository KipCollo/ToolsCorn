# Data Constraints

Data constraints in SQL are used to specify rules for the data in a table. Constraints are used to limit the type of data that can go into a table. This ensures the accuracy and reliability of the data in the table.

## Types of SQL Data Constraints

1. **NOT NULL Constraint**: Ensures that a column cannot have a NULL value.

The `NOT NULL` constraint in SQL ensures that a column cannot have a NULL value. Thus, every row/record must contain a value for that column. It is a way to enforce certain fields to be mandatory while inserting records or updating records in a table.

For instance, if you're designing a table for employee data, you might want to ensure that the employee's `id` and `name` are always provided. In this case, you'd use the `NOT NULL` constraint.

Here's an example of how you would define a `NOT NULL` constraint when creating a table:

```sql
CREATE TABLE Employees (
    ID int NOT NULL,
    Name varchar(255) NOT NULL,
    Age int,
    Address varchar(255)
);
```

In this example, the `ID` and `Name` fields are mandatory for each record.

You can also add a `NOT NULL` constraint to an existing table using the `ALTER TABLE` statement. However, make sure there are no NULL values in the column before adding the `NOT NULL` constraint.

Here's an example:

```sql
ALTER TABLE Employees
MODIFY Address varchar(255) NOT NULL;
```

This command will modify the table `Employees` and set the `Address` column to be `NOT NULL`.

_Note:_ In some SQL systems like PostgreSQL, you use the `ALTER TABLE` command followed by `SET NOT NULL`.

---

Be aware that if you try to insert a record without a value for a `NOT NULL` column, the database will return an error and the operation will fail.
Ensure data compatibility before setting the `NOT NULL` constraint.

For Example:

```sql
CREATE TABLE Students (
    ID int NOT NULL,
    Name varchar(255) NOT NULL,
    Age int
);
```

2. **UNIQUE Constraint**: Ensures that all values in a column are different.

The `UNIQUE` constraint ensures that all values in a column are different; that is, each value in the column should occur only once.

Both the `UNIQUE` and `PRIMARY KEY` constraints provide a guarantee for uniqueness for a column or set of columns. However, a primary key cannot contain `NULL` since it uniquely identifies each row, and each table can have only one primary key. On the other hand, a `UNIQUE` constraint allows for one `NULL` value, and a table can have multiple `UNIQUE` constraints.

## Syntax

```sql
CREATE TABLE table_name (
    column1 data_type UNIQUE,
    column2 data_type,
    column3 data_type,
   ....
);
```

Here, `UNIQUE` is the constraint's name, whereas `column1` and `data_type` refer to the column and data type for which we're setting the constraint, respectively.

Suppose, for instance, we are creating a table named "Employees". We want the "Email" column to contain only unique values to avoid any duplication in email addresses.

Here's how we can impose a `UNIQUE` constraint on the "Email" column:

```sql
CREATE TABLE Employees (
    ID int NOT NULL,
    Name varchar (255) NOT NULL,
    Email varchar (255) UNIQUE
);
```

In this SQL command, we are telling the SQL server that the "Email" column cannot have the same value in two or more rows.

To add a `UNIQUE` constraint to an existing table, you would use the `ALTER TABLE` command. Here is the syntax:

```sql
ALTER TABLE table_name
ADD UNIQUE (column1, column2, ...);
```

Here, `table_name` is the name of the table on which we're defining the constraint, and `column1`, `column2`, etc., are the names of the columns included in the constraint.

The `ALTER TABLE` command is also used to drop a `UNIQUE` constraint. The syntax to drop a `UNIQUE` constraint is:

```sql
ALTER TABLE table_name
DROP CONSTRAINT constraint_name;
```

Here, `constraint_name` is the name of the `UNIQUE` constraint that you want to drop.

For Example:

```sql
CREATE TABLE Students (
    ID int NOT NULL UNIQUE,
    Name varchar(255) NOT NULL,
    Age int
);
```

3. **PRIMARY KEY Constraint**: Uniquely identifies each record in a database table. Primary keys must contain UNIQUE values. Exactly the same as the UNIQUE constraint but there can be many unique constraints in a table, but only one PRIMARY KEY constraint per table.

A primary key is a special relational database table field (or combination of fields) designated to uniquely identify all table records. A primary key's main features are:

- It must contain a unique value for each row of data.
- It cannot contain null values.

You define a primary key for a table using the `PRIMARY KEY` constraint. A table can have only one primary key. You can define a primary key in SQL when you create or modify a table.

In SQL, you can create a table with a primary key by using `CREATE TABLE` syntax.

```sql
CREATE TABLE Employees (
    ID INT PRIMARY KEY,
    NAME TEXT,
    AGE INT,
    ADDRESS CHAR(50)
);
```

In this example, `ID` is the primary key which must consist of unique values and can't be null.

If you want to add a primary key to an existing table, you can use `ALTER TABLE` syntax.

```sql
ALTER TABLE Employees
ADD PRIMARY KEY (ID);
```

This will add a primary key to `ID` column in the `Employees` table.

_Composite Primary Key_ - We can also use multiple columns to define a primary key. Such key is known as composite key.

```sql
CREATE TABLE Customers (
    CustomerID INT,
    StoreID INT,
    CONSTRAINT pk_CustomerID_StoreID PRIMARY KEY (CustomerID,StoreID)
);
```

In this case, each combination of `CustomerID` and `StoreID` must be unique across the whole table.

    For Example:

    ```sql
    CREATE TABLE Students (
        ID int NOT NULL,
        Name varchar(255) NOT NULL,
        Age int,
        PRIMARY KEY (ID)
    );
    ```

4. **FOREIGN KEY Constraint**: Prevents actions that would destroy links between tables. A FOREIGN KEY is a field (or collection of fields) in one table that refers to the PRIMARY KEY in another table.

A foreign key is a key used to link two tables together. It is a field (or collection of fields) in one table that refers to the primary key in another table. The table with the foreign key is called the child table, and the one with the primary key is called the referenced or parent table.

The SQL used to add a foreign key constraint is:

```sql
ALTER TABLE child_table
ADD FOREIGN KEY (fk_column)
REFERENCES parent_table (parent_key_column)
```

Where:

- `child_table` is the table where you want to add the foreign key
- `fk_column` is the field in the child table that you want to use as foreign key
- `parent_table` is the table being referenced by the foreign key
- `parent_key_column` is the column in `parent_table` that `fk_column` points to

Suppose we have two tables, `Orders` and `Customers` where `Orders` table has a column `customer_id` that should point to a Customer. If `Customers` has a `customer_id` column as the primary key then you can create a foreign key as follows

```sql
ALTER TABLE Orders
ADD FOREIGN KEY (customer_id)
REFERENCES Customers (customer_id);
```

This means that for every row in `Orders`, the `customer_id` value must match a value in the `Customers` table, ensuring data integrity.

_Note_ - Please note that MySQL requires you to have the foreign key columns be indexed for performance reasons. If they aren't indexed already, the `FOREIGN KEY` constraint will implicitly index them for you. Also, a significant thing to note is, InnoDB does not support the 'foreign key check' in CREATE TABLE statements, instead, you must use ALTER TABLE after the table has been created.

Not all database systems support all types of keys, and different systems support different syntax for them. The examples above are in SQL syntax, which is supported by most databases.

For Example:

```sql
CREATE TABLE Orders (
    OrderID int NOT NULL,
    OrderNumber int NOT NULL,
    ID int,
    PRIMARY KEY (OrderID),
    FOREIGN KEY fk_orders_customers (ID) REFERENCES Students (ID) ON UPDATE CASCADE ON DELETE NO ACTION
);
```

5. **CHECK Constraint**: The CHECK constraint ensures that all values in a column satisfies certain conditions.

In SQL, `CHECK` is a constraint that limits the value range that can be placed in a column. It enforces domain integrity by limiting the values in a column to meet a certain condition.

`CHECK` constraint can be used in a column definition when you create or modify a table.

To use the `CHECK` constraint, you can follow this syntax:

```sql
CREATE TABLE table_name (
    column1 datatype CONSTRAINT constraint_name CHECK (condition),
    column2 datatype,
    ...
);
```

If you need to apply the `CHECK` constraint on multiple columns, use the following syntax:

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    ...,
    CONSTRAINT constraint_name CHECK (condition)
);
```

Here is an example of applying a `CHECK` constraint on a single column:

```sql
CREATE TABLE Employees (
    ID int NOT NULL,
    Age int,
    Salary int CHECK (Salary>0),
);
```

Above SQL statement ensures that the salary of all employees in the Employees table must be more than 0.

Here is an example of applying a `CHECK` constraint on multiple columns:

```sql
CREATE TABLE Employees (
    ID int NOT NULL,
    Age int,
    Salary int,
    CONSTRAINT CHK_Person CHECK (Age>=18 AND Salary>=0)
);
```

Above SQL ensures that the persons' age must be greater than or equal to 18, and their salary is more than or equal to 0.

It is also possible to use the `ALTER TABLE` command to add a `CHECK` constraint after the table has been created.

```sql
ALTER TABLE Employees
ADD CONSTRAINT CHK_EmployeeAge CHECK (Age >= 21 AND Age <= 60);
```

Above SQL ensures that the employees' age must be between 21 and 60.
For Example:

```sql
CREATE TABLE Students (
    ID int NOT NULL,
    Name varchar(255) NOT NULL,
    Age int,
    CHECK (Age>=18)
);
```

6. **DEFAULT Constraint**: Provides a default value for a column when none is specified.

   For Example:

   ```sql
   CREATE TABLE Students (
       ID int NOT NULL,
       Name varchar(255) NOT NULL,
       Age int,
       City varchar(255) DEFAULT 'Unknown'
   );
   ```

7. **INDEX Constraint**: Used to create and retrieve data from the database very quickly.

   For Example:

   ```sql
   CREATE INDEX idx_name
   ON Students (Name);
   ```

   Note: Indexes are not a part of the SQL standard and are not supported by all databases.
