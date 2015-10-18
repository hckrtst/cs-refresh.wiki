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

