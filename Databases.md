##General
* Two main types of databases:
 * Relational
 * Non-relational

##Relational
* Data stored in tables
* Uses SQL for access
* Schema must be defined for data i.e.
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