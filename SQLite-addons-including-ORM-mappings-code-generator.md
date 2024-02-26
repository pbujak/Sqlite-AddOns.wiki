
![orm-mappings](https://github.com/pbujak/Sqlite-AddOns/assets/9470346/df205975-5fd7-4739-951f-b4cdb5e78bf2)
![orm-mappings](https://github.com/pbujak/Sqlite-AddOns/assets/9470346/3b2095af-ca90-4b54-910e-115b9c93cd20)
# Abstract
The _sqlite_stub_maker_ tool can be used to generate a SQLite database stub and C++ code stubs related to ORM mappings defined in an XML as input. In order the _sqlite_wrapper_ is a library, an intermediate layer between _sqlite3_ itself and client applications.

## sqlite_stub_maker
It is a command line tool, that parses SQL script with DDL commands creating tables, views, indexes and triggers. The SQL script can contain also unit-tests for triggers, in this case can be for example INSERT/DELETE commands related to views with INSTEAD OF triggers. 

**Usage:**

`
sqlite_stub_maker sql_ddl_script.sql -o target_stub_database.db3 -c code_generation_directory
`

This kind of SQL provides the following extensions, that can be useful in unit tests:
* Assertions - when the condition is not satisied the error is generated:

`ASSERT SELECT COUNT(*) FROM MyDataTable > 0;`

* Variables - the T-SQL like variable can hold the result from the previous command and be later used in the next one.

`SET @id = SELECT ID FROM Table2 ORDER BY ID DESC LIMIT 1;`

`UPDATE Table2 SET Name="Peter" WHERE ID=@id;`

**Both variables and assertions cannot be used inside triggers.**


***
The first line of SQL script should have an --#include-orm-mappings metacommand to include XML file with ORM mappings between database and C++ code.

`--#include-orm-mappings "orm-mappings.xml"`

The XML file should have the following structure:







