#Intro
* Two main types of databases:
 * Relational
 * Non-relational

##Relational
* Data stored in tables
* Uses SQL for access
* Each table needs a *schema* which looks something like this

```sql
Player (
  name   CHAR(32), 
  number INTEGER(4)
);
Stats (
  number      INTEGER(4), 
  totalPoints INTEGER(4),
  year        CHAR(20)
);
```
Typically we would create it as 
```
CREATE TABLE person (
    id INTEGER PRIMARY KEY,
    first_name TEXT,
    last_name TEXT,
    age INTEGER
); 
```
* Tables tend to have keys
 * A primary key is the index of the data stored in the tables
   * Must be unique for that table
* A foreign key is the primary key from another table
 * This is helpful in establishing a relationship between tables
 * Foreign keys is not all rainbows though, there are tradeoffs

* Tradeoffs on using foreign keys
 http://stackoverflow.com/questions/83147/whats-wrong-with-foreign-keys

* We can improve the definition above by explicitly defining primary and foreign keys
```sql
Player (
  name   CHAR(32), 
  number INTEGER(4) PRIMARY KEY
);
Stats (
  number      INTEGER(4), 
  totalPoints INTEGER(4),
  year        CHAR(20)
); 
```

###Basic Examples
```
CREATE TABLE person (
    id INTEGER PRIMARY KEY,
    first_name TEXT,
    last_name TEXT,
    age INTEGER
);

CREATE TABLE pet (
    id INTEGER PRIMARY KEY,
    name TEXT,
    breed TEXT,
    age INTEGER,
    dead INTEGER
);

create table person_pet (
    person_id INTEGER,
    pet_id INTEGER
);

INSERT INTO person (id, first_name, last_name, age)
    VALUES (0, "E.", "Codd", 37);
```

Let's build the db and try this
```
sqlite3 ex2.db < ex2.sql
Sankets-Mac-mini:basics sanket$ sqlite ex2.db
sqlite3 ex2.db
SQLite version 3.8.10.2 2015-05-20 18:17:19
Enter ".help" for usage hints.
sqlite> select * from person;   
0|E.|Codd|37
```

If try to insert the same key again then what happens?
```
INSERT INTO person (id, first_name, last_name, age)
        VALUES (0, "E.", "Codd", 37);
```
This:
```
Sankets-Mac-mini:basics sanket$ rm ex2.db
Sankets-Mac-mini:basics sanket$ sqlite3 ex2.db < ex2.sql
Error: near line 24: UNIQUE constraint failed: person.id
```


Here is an example where foreign keys can help maintain referential integrity

```
CREATE TABLE person (
    person_id INTEGER PRIMARY KEY,
    first_name TEXT,
    last_name TEXT,
    age INTEGER
);

CREATE TABLE pet (
    pet_id INTEGER PRIMARY KEY,
    name TEXT,
    age INTEGER
);

create table person_pet (
    person_id INTEGER,
    pet_id INTEGER,
    foreign key (person_id) references person,
    foreign key (pet_Id) references pet
);

INSERT INTO person (person_id, first_name, last_name, age)
    VALUES (0, "Jane", "Smith", 27),
    (1, "Janet", "Hall", 17),
    (3, "Melody", "Graham", 13);

insert into pet(pet_id, name, age)
  VALUES (0, "Flash", 2),
  (1, "Doozer", 4),
  (2, "Puggy", 2);

insert into person_pet VALUES
  (0, 1),
  (1, 0),
  (3, 2);

/* Since there are no ids with 100 and 20 this should
fail

To fail this we need to enable
sqlite> PRAGMA foreign_keys = ON;
*/
insert into person_pet VALUES
  (100, 20);
```

By default, sqlite will allow the last insert. Once the pragma is enabled, we will see a failure:

```
sqlite> .read ex4.sql
Error: near line 36: FOREIGN KEY constraint failed
```

##Data types
Beware of nuances with data types. For example. this is what sqlite uses:
* NULL. The value is a NULL value.
* INTEGER. The value is a signed integer, stored in 1, 2, 3, 4, 6, or 8 bytes depending on the magnitude of the value.
* REAL. The value is a floating point value, stored as an 8-byte IEEE floating point number.
* TEXT. The value is a text string, stored using the database encoding (UTF-8, UTF-16BE or UTF-16LE).
* BLOB. The value is a blob of data, stored exactly as it was input.

###Joins
* Inner
* Outer

###Joins examples
> Grey cells @ work
More details here http://www.codeproject.com/Articles/33052/Visual-Representation-of-SQL-Joins

##Database normalization

##Database sharding

##The Nosql bandwagon
Use caution before jumpin on this bandwagon
https://andrewwhitehouse.wordpress.com/2010/04/24/nosql-is-it-time-to-ditch-your-relational-database/
http://stackoverflow.com/questions/4127386/how-is-the-data-in-a-mongodb-database-stored-on-disk
