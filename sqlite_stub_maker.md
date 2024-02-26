## The stub database and C++ code generator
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
![orm-mappings](https://github.com/pbujak/Sqlite-AddOns/assets/9470346/aa69e9e9-a2e4-43ff-b058-e97f464a172a)

**Both SQL and XML could be found in code subdirectory _sqlite_addon_examples_**.

***
## The internal leverage
1. The _main_ function in _sqlite_stub_maker.cpp_ parses arguments (sources _arguments.*_ ).
2. The SQL file is loaded into memory by function _loadSqlScript_ (sources _load_sql_script.*_ ). The metacommand --#include_orm_mappings is parsed inside.
3. The XML file with ORM mappings is loaded by function _loadOrmMappings_ (sources _load_orm_mappings.*_, _xml_node*.*_ ).
4. The in-memory SQLite database is created while parsing the previously loaded SQL script using function _buildSqliteDatabase_ ( sources _build_sqlite_database.*_, _split_sql_into_commands.*_, _sql_engine.*_, _sql_lint.*_ ).
>
* The SQL is splitted into particular SQL commands (comment blocks are skipped).
* 
