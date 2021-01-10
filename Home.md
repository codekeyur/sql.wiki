Welcome to the sql wiki!

### String Types in SQL
**CHAR(x)** : Use to store fixed length Strings 

**VARCHAR(x)**: Use to store variable length strings like usernames, passwords address, 
                       emails and so on….. max size 64KB
We can also use them to store numerics values like zip code and phone numbers.
Always try to be consistent in using them for example
Use VARCHAR(50) for short Strings and VARCHAR(255) For medium-length strings. This will simplify the maintenance of database.

**MEDIUMTEXT** : Use to store JSON objects, CSV Strings and short-medium books. 
                          Max Size 16 MB

**LONGTEXT** : Use to store textbooks and years of logs files. Max Size 4GB
**TINYTEXT **: max size 255 bytes
_TEXT_       : max size 64KB

### Integer Types in SQL

**TINYINT** : 1byte [-128,127]
**UNSIGNED TINYINT **:  [0,255]. Useful to store only positive value.

**SMALLINT**  : 2b [-32K, 32K]

**MEDIUMINT** : 3b [-8M, 8M]

**INT**       : 4b [-2B, 2B]

**BIGINT**    : 8b [-9Z, 9Z]

### Floating Types
**DECIMAL** (precision, scale), FLOAT : 4b , DOUBLE : 8b

DEC, NUMERIC, FIXED are same data types

### Boolean Types
BOOL OR BOOLEAN

ENUM and SET Types use to write fix length of strings

ENUM( ‘small’, ‘medium’, ‘large’)

SET(……)

### DATE and TIME types
**DATE**

**TIME**

**DATETIME**  : 8b

**TIMESTAMP** : 4b (store up to year 2038)

**YEAR**

### BLOB Types

Use to store large binary datas. Like images, pdfs, videos etc.

**TINYBLOB**    : 255b

**BLOB**        : 65KB

**MEDIUMBLOB**  : 16MB

**LONGBLOB**    : 4GB