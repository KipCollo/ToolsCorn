# Relationships

Relationships in SQL define how tables in a relational database are connected and interact through foreign keys, ensuring data integrity and enabling efficient data retrieval by allowing data to be linked across multiple tables.

**Type of Relationships in SQL** - There are different types of relationships: one-to-one, one-to-many, many-to-many, and self-referencing.

_One-to-One Relationship_ - Each record in Table A is associated with one and only one record in Table B, and vice versa.
Setup: Include a foreign key in one of the tables that references the primary key of the other table.

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50));

CREATE TABLE user_profiles (
    profile_id INT PRIMARY KEY,
    user_id INT UNIQUE,
    profile_data VARCHAR(255),
    FOREIGN KEY (user_id) REFERENCES users(user_id));
```

users table

| id  | First_name |
| --- | ---------- |
| 1   | John       |
| 2   | Collins    |

user_profiles table

| ProfileID | user_id | profile_data |
| --------- | ------- | ------------ |
| p01       | 1       | abc          |
| p02       | 2       | xyz          |

_One-to-Many Relationship_ - Each record in Table A can be associated with multiple records in Table B, but each record in Table B is associated with only one record in Table A.
Setup: Include a foreign key in the "many" side table (Table B) that references the primary key of the "one" side table (Table A).

```sql
CREATE TABLE owner_table (
    id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    gender VARCHAR(10),
    mobile_number VARCHAR(15)
);

CREATE TABLE pet_table (
    PetID INT PRIMARY KEY,
    name VARCHAR(50),
    gender VARCHAR(10),
    dob DATE,
    birth_place VARCHAR(100),
    category VARCHAR(20),
    owner_id INT,
    FOREIGN KEY (owner_id) REFERENCES owner_table(id)
);
```

owner_table(owning side)

| id  | First_name | last_name | gender | mobile_number |
| --- | ---------- | --------- | ------ | ------------- |
| 1   | John       | Doe       | Male   | 0712345678    |

pet_table(non-owning side)

| PetID | name   | gender | dob        | birth_place        | category | owner_id |
| ----- | ------ | ------ | ---------- | ------------------ | -------- | -------- |
| 1     | Tommy  | Male   | 09-09-2020 | NULL               | Domestic | 1        |
| 2     | Muffin | Female | NULL       | Colo National Park | Wild     | 1        |

_Many-to-Many Relationship_ - Each record in Table A can be associated with multiple records in Table B, and vice versa.
Setup: Create an intermediate table (also known as a junction or linking table) that contains foreign keys referencing both related tables.

```sql
CREATE TABLE owner_table (
    id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    gender VARCHAR(10),
    mobile_number VARCHAR(15)
);


CREATE TABLE pet_table (
    PetID INT PRIMARY KEY,
    name VARCHAR(50),
    gender VARCHAR(10),
    dob DATE,
    birth_place VARCHAR(100),
    category VARCHAR(20)
);

CREATE TABLE owner_pet (
    owner_id INT,
    pet_id INT,
    PRIMARY KEY (owner_id, pet_id), -- Prevents duplicate owner-pet pairs
    FOREIGN KEY (owner_id) REFERENCES owner_table(id),
    FOREIGN KEY (pet_id) REFERENCES pet_table(PetID)
);
```

owner_table(owning side)

| id  | First_name | last_name | gender | mobile_number |
| --- | ---------- | --------- | ------ | ------------- |
| 1   | John       | Doe       | Male   | 0712345678    |
| 2   | Collins    | medo      | Male   | 0989325533    |

pet_table(non-owning side)

| PetID | name   | gender | dob        | birth_place        | category |
| ----- | ------ | ------ | ---------- | ------------------ | -------- |
| 1     | Tommy  | Male   | 09-09-2020 | NULL               | Domestic |
| 2     | Muffin | Female | NULL       | Colo National Park | Wild     |
| 3     | Zuffin | Female | 10-02-2027 | Colo National Park | Wild     |
| 4     | Ffin   | Male   | NULL       | Colo National Park | Wild     |

owner_pet table

| owner_id | pet_id |
| -------- | ------ |
| 1        | 1      |
| 1        | 2      |
| 1        | 3      |
| 2        | 2      |
| 2        | 3      |
| 2        | 4      |
