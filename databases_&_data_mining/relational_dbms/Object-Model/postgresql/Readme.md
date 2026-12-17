# Introduction to PostgreSQL

PostgreSQL is a powerful, open-source Object-Relational Database Management System (ORDBMS) that is known for its robustness, extensibility, and SQL compliance. It was initially developed at the University of California, Berkeley, in the 1980s and has since become one of the most popular open-source databases in the world.

PostgreSQL is an object-relational database management system (ORDBMS) based on POSTGRES,Version 4.21, developed at the University of California at Berkeley Computer Science Department.POSTGRES pioneered many concepts that only became available in some commercial database systems much later.

In this introductory guide, we will discuss some of the key features and capabilities of PostgreSQL, as well as its use cases and benefits. This guide is aimed at providing a starting point for users who are looking to dive into the world of PostgreSQL and gain a foundational understanding of the system.

PostgreSQL is an open-source descendant of this original Berkeley code. It supports a large part of the SQL standard and offers many modern features:

- complex queries
- foreign keys
- triggers
- updatable views
- transactional integrity
- multiversion concurrency control

Also, PostgreSQL can be extended by the user in many ways, for example by adding new

- data types
- functions
- operators
- aggregate functions
- index methods
- procedural languages

And because of the liberal license, PostgreSQL can be used, modified, and distributed by anyone free of charge for any purpose, be it private, commercial, or academic.

## Key Features

- **ACID Compliance**: PostgreSQL is fully ACID-compliant, ensuring the reliability and data integrity of the database transactions.
- **Extensibility**: PostgreSQL allows users to define their data types, operators, functions, and more. This makes it highly customizable and adaptable to various use cases.
- **Concurrency Control**: Through its Multi-Version Concurrency Control (MVCC) mechanism, PostgreSQL efficiently handles concurrent queries without lock contention.
- **Full-Text Search**: PostgreSQL provides powerful text searching capabilities, including text indexing and various search functions.
- **Spatial Database Capabilities**: Through the PostGIS extension, PostgreSQL offers support for geographic objects and spatial querying, making it ideal for GIS applications.
- **High Availability**: PostgreSQL has built-in support for replication, allowing for high availability and fault tolerance.

## Benefits of PostgreSQL

- One of the key benefits of PostgreSQL is its open-source and community-driven approach, which means that it is _free_ for use and is continuously worked on and improved by a dedicated group of developers.
- It is highly scalable, making it suitable for both small-scale projects and large-scale enterprise applications.
- It is platform-independent, which means it can run on various operating systems like Windows, Linux, and macOS.

## Use Cases

PostgreSQL can be used for a wide variety of applications, thanks to its versatility and extensibility. Some common use cases include:

- Web applications
- Geographic Information Systems (GIS)
- Data warehousing and analytics
- Financial and banking systems
- Content management systems (CMS)
- Enterprise Resource Planning (ERP) systems

## Data Types

**Numeric Types** - Numeric types consist of two-, four-, and eight-byte integers, four- and eight-byte floating-point numbers, and selectable-precision decimals.

| Name                  | Storage Size | Description                     | Range                                                     |
| :-------------------- | :----------- | :------------------------------ | :-------------------------------------------------------- |
| `smallint`            | 2 bytes      | small-range integer             | -32768 to +32767                                          |
| `integer`             | 4 bytes      | typical choice for integer      | -2147483648 to +2147483647                                |
| `bigint`              | 8 bytes      | large-range integer             | -9223372036854775808 to +9223372036854775807              |
| `decimal` / `numeric` | variable     | user-specified precision, exact | up to 131072 digits before, 16383 after the decimal point |
| `real`                | 4 bytes      | variable-precision, inexact     | 6 decimal digits precision                                |
| `double precision`    | 8 bytes      | variable-precision, inexact     | 15 decimal digits precision                               |
| `smallserial`         | 2 bytes      | small autoincrementing integer  | 1 to 32767                                                |
| `serial`              | 4 bytes      | autoincrementing integer        | 1 to 2147483647                                           |
| `bigserial`           | 8 bytes      | large autoincrementing integer  | 1 to 9223372036854775807                                  |

_Integer Types_ - The types `smallint`, `integer`, and `bigint` store whole numbers, that is, numbers without fractional components, of various ranges. Attempts to store values outside of the allowed range will result in an error.
The type integer is the common choice, as it offers the best balance between range, storage size, and performance. The smallint type is generally only used if disk space is at a premium. The bigint type is designed to be used when the range of the integer type is insufficient.
SQL only specifies the integer types integer (or int), smallint, and bigint. The type names int2, int4, and int8 are extensions, which are also used by some other SQL database systems.

_Arbitrary Precision Numbers_ - The type `numeric` can store numbers with a very large number of digits. It is especially recommended for storing monetary amounts and other quantities where exactness is required. Calculations with numeric values yield exact results where possible, e.g., addition, subtraction, multiplication. However, calculations on numeric values are very slow compared to the integer types, or to the floating-point types.
We use the following terms below: The precision of a numeric is the total count of significant digits in the whole number, that is, the number of digits to both sides of the decimal point. The scale of a numeric is the count of decimal digits in the fractional part, to the right of the decimal point. So the number 23.5141 has a precision of 6 and a scale of 4. Integers can be considered to have a scale of zero.

The types `decimal` and `numeric` are equivalent. Both types are part of the SQL standard.

_Floating-Point Types_ - The data types `real` and `double precision` are inexact, variable-precision numeric types. On all currently supported platforms, these types are implementations of IEEE Standard 754 for Binary Floating-Point Arithmetic (single and double precision, respectively), to the extent that the underlying processor, operating system, and compiler support it.
Inexact means that some values cannot be converted exactly to the internal format and are stored as approximations, so that storing and retrieving a value might show slight discrepancies. Managing these errors and how they propagate through calculations is the subject of an entire branch of mathematics and computer science and will not be discussed here, except for the following points:

1. If you require exact storage and calculations (such as for monetary amounts), use the numeric type instead.
2. If you want to do complicated calculations with these types for anything important, especially if you rely on certain behavior in boundary cases (infinity, underflow), you should evaluate the implementation carefully.
3. Comparing two floating-point values for equality might not always work as expected.

PostgreSQL also supports the SQL-standard notations `float` and `float(p)` for specifying inexact numeric types. Here, p specifies the minimum acceptable precision in binary digits. PostgreSQL accepts float(1) to float(24) as selecting the real type, while float(25) to float(53) select double precision. Values of p outside the allowed range draw an error. float with no precision specified is taken to mean double precision.

_Serial Types_ - The data types smallserial, serial and bigserial are not true types, but merely a notational convenience for creating unique identifier columns (similar to the AUTO_INCREMENT property supported by some other databases). In the current implementation, specifying:

```sql
CREATE TABLE tablename (
    colname SERIAL
);
```

is equivalent to specifying:

```sql
CREATE SEQUENCE tablename_colname_seq AS integer;
CREATE TABLE tablename (
    colname integer NOT NULL DEFAULT nextval('tablename_colname_seq')
);
ALTER SEQUENCE tablename_colname_seq OWNED BY tablename.colname;
```

Thus, we have created an integer column and arranged for its default values to be assigned from a sequence generator. A NOT NULL constraint is applied to ensure that a null value cannot be inserted. (In most cases you would also want to attach a UNIQUE or PRIMARY KEY constraint to prevent duplicate values from being inserted by accident, but this is not automatic.) Lastly, the sequence is marked as “owned by” the column, so that it will be dropped if the column or table is dropped.
To insert the next value of the sequence into the serial column, specify that the serial column should be assigned its default value. This can be done either by excluding the column from the list of columns in the INSERT statement, or through the use of the DEFAULT key word.

The type names `serial` and `serial4` are equivalent: both create integer columns. The type names `bigserial` and `serial8` work the same way, except that they create a bigint column. bigserial should be used if you anticipate the use of more than 231 identifiers over the lifetime of the table. The type names `smallserial` and `serial2` also work the same way, except that they create a smallint column.
The sequence created for a serial column is automatically dropped when the owning column is dropped. You can drop the sequence without dropping the column, but this will force removal of the column default expression.

8.2. Monetary Types

**Character Types** - SQL defines two primary character types: `character varying(n)` and `character(n)`, where n is a positive integer. Both of these types can store strings up to n characters (not bytes) in length. An attempt to store a longer string into a column of these types will result in an error, unless the excess characters are all spaces, in which case the string will be truncated to the maximum length. (This somewhat bizarre exception is required by the SQL standard.) However, if one explicitly casts a value to character varying(n) or character(n), then an over-length value will be truncated to n characters without raising an error. (This too is required by the SQL standard.) If the string to be stored is shorter than the declared length, values of type character will be space-padded; values of type character varying will simply store the shorter string.

| Name                                   | Description                              |
| :------------------------------------- | :--------------------------------------- |
| `character varying(n)`, `varchar(n)`   | variable-length with limit               |
| `character(n)`, `char(n)`, `bpchar(n)` | fixed-length, blank-padded               |
| `bpchar`                               | variable unlimited length, blank-trimmed |
| `text`                                 | variable unlimited length                |

In addition, PostgreSQL provides the `text` type, which stores strings of any length. Although the text type is not in the SQL standard, several other SQL database management systems have it as well. text is PostgreSQL's native string data type, in that most built-in functions operating on strings are declared to take or return text not character varying. For many purposes, character varying acts as though it were a domain over text.

The type name `varchar` is an alias for character varying, while bpchar (with length specifier) and char are aliases for character. The varchar and char aliases are defined in the SQL standard; bpchar is a PostgreSQL extension.

**Binary Data Types**
8.4.1. bytea Hex Format
8.4.2. bytea Escape Format

**Date/Time Types** - PostgreSQL supports the full set of SQL date and time types. Dates are counted according to the Gregorian calendar, even in years before that calendar was introduced.

| Name                                      | Storage Size | Description                                   | Low Value        | High Value      | Resolution    |
| :---------------------------------------- | :----------- | :-------------------------------------------- | :--------------- | :-------------- | :------------ |
| `timestamp [ (p) ] [ without time zone ]` | 8 bytes      | both date and time (no time zone conversion)  | 4713 BC          | 294276 AD       | 1 microsecond |
| `timestamp [ (p) ] with time zone`        | 8 bytes      | both date and time, with time zone conversion | 4713 BC          | 294276 AD       | 1 microsecond |
| `date`                                    | 4 bytes      | date (no time of day)                         | 4713 BC          | 5874897 AD      | 1 day         |
| `time [ (p) ] [ without time zone ]`      | 8 bytes      | time of day (no date)                         | 00:00:00         | 24:00:00        | 1 microsecond |
| `time [ (p) ] with time zone`             | 12 bytes     | time of day (no date), with time zone         | 00:00:00+1559    | 24:00:00-1559   | 1 microsecond |
| `interval [ fields ] [ (p) ]`             | 16 bytes     | time interval                                 | -178000000 years | 178000000 years | 1 microsecond |

_Date/Time Input_ - Date and time input is accepted in almost any reasonable format, including ISO 8601, SQL-compatible, traditional POSTGRES, and others. (PostgreSQL does not support ISO 8601-optional signed years.) For some formats, ordering of day, month, and year in date input is ambiguous and there is support for specifying the expected ordering of these fields. Set the DateStyle parameter to MDY to select month-day-year interpretation, DMY to select day-month-year interpretation, or YMD to select year-month-day interpretation.
PostgreSQL is more flexible in handling date/time input than the SQL standard requires.

`Dates` -

`Times` - The time-of-day types are time [ (p) ] without time zone and time [ (p) ] with time zone. time alone is equivalent to time without time zone.
Valid input for these types consists of a time of day followed by an optional time zone. (See Table 8.11 and Table 8.12.) If a time zone is specified in the input for time without time zone, it is silently ignored. You can also specify a date but it will be ignored, except when you use a time zone name that involves a daylight-savings rule, such as America/New_York. In this case specifying the date is required in order to determine whether standard or daylight-savings time applies. The appropriate time zone offset is recorded in the time with time zone value and is output as stored; it is not adjusted to the active time zone.

`Time Stamps` - Valid input for the time stamp types consists of the concatenation of a date and a time, followed by an optional time zone, followed by an optional AD or BC. (Alternatively, AD/BC can appear before the time zone, but this is not the preferred ordering.)

`Special Values` - PostgreSQL supports several special date/time input values for convenience, as shown in Table 8.13. The values infinity and -infinity are specially represented inside the system and will be displayed unchanged; but the others are simply notational shorthands that will be converted to ordinary date/time values when read. (In particular, now and related strings are converted to a specific time value as soon as they are read.) All of these values need to be enclosed in single quotes when used as constants in SQL commands.

8.5.2. Date/Time Output
8.5.3. Time Zones
8.5.4. Interval Input
8.5.5. Interval Output

**Boolean Type** - PostgreSQL provides the standard SQL type boolean.The boolean type can have several states: “true”, “false”, and a third state, “unknown”, which is represented by the SQL null value.
Boolean constants can be represented in SQL queries by the SQL key words TRUE, FALSE, and NULL.
The datatype input function for type boolean accepts these string representations for the “true” state:- true, yes, on, 1 and these representations for the “false” state:- false, no, off,0

The datatype output function for type boolean always emits either t or f.

```sql
CREATE TABLE test1 (a boolean, b text);

INSERT INTO test1 VALUES (TRUE, 'sic est');
INSERT INTO test1 VALUES (FALSE, 'non est');

SELECT * FROM test1;
 a |    b
---+---------
 t | sic est
 f | non est
```

**Enumerated Types** - Enumerated (enum) types are data types that comprise a static, ordered set of values. They are equivalent to the enum types supported in a number of programming languages. An example of an enum type might be the days of the week, or a set of status values for a piece of data.

_Declaration of Enumerated Types_ - Enum types are created using the CREATE TYPE command.Once created, the enum type can be used in table and function definitions much like any other type:

```sql
CREATE TYPE mood AS ENUM ('sad', 'ok', 'happy');

CREATE TABLE person (
    name text,
    current_mood mood
);

INSERT INTO person VALUES ('Moe', 'happy');
SELECT * FROM person WHERE current_mood = 'happy';
 name | current_mood
------+--------------
 Moe  | happy
(1 row)
```

8.7.2. Ordering
8.7.3. Type Safety

_Implementation Details_ - Enum labels are case sensitive, so 'happy' is not the same as 'HAPPY'. White space in the labels is significant too.
Although enum types are primarily intended for static sets of values, there is support for adding new values to an existing enum type, and for renaming values (see ALTER TYPE). Existing values cannot be removed from an enum type, nor can the sort ordering of such values be changed, short of dropping and re-creating the enum type.
An enum value occupies four bytes on disk. The length of an enum value's textual label is limited by the NAMEDATALEN setting compiled into PostgreSQL; in standard builds this means at most 63 bytes.
The translations from internal enum values to textual labels are kept in the system catalog pg_enum. Querying this catalog directly can be useful.

8.8. Geometric Types
8.8.1. Points
8.8.2. Lines
8.8.3. Line Segments
8.8.4. Boxes
8.8.5. Paths
8.8.6. Polygons
8.8.7. Circles
8.9. Network Address Types
8.9.1. inet
8.9.2. cidr
8.9.3. inet vs. cidr
8.9.4. macaddr
8.9.5. macaddr8
8.10. Bit String Types
8.11. Text Search Types
8.11.1. tsvector
8.11.2. tsquery
8.12. UUID Type
8.13. XML Type
8.13.1. Creating XML Values
8.13.2. Encoding Handling
8.13.3. Accessing XML Values
8.14. JSON Types
8.14.1. JSON Input and Output Syntax
8.14.2. Designing JSON Documents
8.14.3. jsonb Containment and Existence
8.14.4. jsonb Indexing
8.14.5. jsonb Subscripting
8.14.6. Transforms
8.14.7. jsonpath Type
8.15. Arrays
8.15.1. Declaration of Array Types
8.15.2. Array Value Input
8.15.3. Accessing Arrays
8.15.4. Modifying Arrays
8.15.5. Searching in Arrays
8.15.6. Array Input and Output Syntax
8.16. Composite Types
8.16.1. Declaration of Composite Types
8.16.2. Constructing Composite Values
8.16.3. Accessing Composite Types
8.16.4. Modifying Composite Types
8.16.5. Using Composite Types in Queries
8.16.6. Composite Type Input and Output Syntax
8.17. Range Types
8.17.1. Built-in Range and Multirange Types
8.17.2. Examples
8.17.3. Inclusive and Exclusive Bounds
8.17.4. Infinite (Unbounded) Ranges
8.17.5. Range Input/Output
8.17.6. Constructing Ranges and Multiranges
8.17.7. Discrete Range Types
8.17.8. Defining New Range Types
8.17.9. Indexing
8.17.10. Constraints on Ranges
8.18. Domain Types
8.19. Object Identifier Types
8.20. pg_lsn Type
8.21. Pseudo-Types

PostgreSQL has a rich set of native data types available to users. Users can add new types to PostgreSQL using the `CREATE TYPE` command.
Each data type has an external representation determined by its input and output functions. Many of the built-in types have obvious external formats. However, several types are either unique to PostgreSQL, such as geometric paths, or have several possible formats, such as the date and time types. Some of the input and output functions are not invertible, i.e., the result of an output function might lose accuracy when compared to the original input.
