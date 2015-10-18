##General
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



###Examples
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
