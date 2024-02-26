## The stub database and C++ code generator
It is a command line tool, that parses SQL script with DDL commands creating tables, views, indexes and triggers. The SQL script can contain also unit-tests for triggers, in this case can be for example INSERT/DELETE commands related to views with INSTEAD OF triggers. 

**Usage:**

`
sqlite_stub_maker sql_ddl_script.sql -o target_stub_database.db3 -c code_generation_directory
`

This kind of SQL provides the following extensions, that can be useful in unit tests:
* **Assertions** - when the condition is not satisied the error is generated:

`ASSERT SELECT COUNT(*) FROM MyDataTable > 0;`

* **Variables** - the T-SQL like variable can hold the result from the previous command and be later used in the next one.

`SET @id = SELECT ID FROM Table2 ORDER BY ID DESC LIMIT 1;`

`UPDATE Table2 SET Name="Peter" WHERE ID=@id;`

**Both variables and assertions cannot be used inside triggers.**


***
The first line of SQL script should have an --#include-orm-mappings metacommand to include XML file with ORM mappings between database and C++ code.

`--#include-orm-mappings "orm-mappings.xml"`

The XML file should have the following structure:
![orm-mappings](https://github.com/pbujak/Sqlite-AddOns/assets/9470346/aa69e9e9-a2e4-43ff-b058-e97f464a172a)

**Both SQL and XML could be found in code subdirectory [_sqlite_addon_examples_](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_addon_examples)**.

***
## The internal leverage
1. The _main_ function in _[sqlite_stub_maker.cpp](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_stub_maker/src/sqlite_stub_maker.cpp)_ parses arguments (sources _arguments.*_ ).
2. The SQL file is loaded into memory by function _loadSqlScript_ (sources _load_sql_script.*_ ). The metacommand --#include_orm_mappings is parsed inside.
3. The XML file with ORM mappings is loaded by function _loadOrmMappings_ (sources _load_orm_mappings.*_, _xml_node*.*_ ).
4. The in-memory SQLite database is created while parsing the previously loaded SQL script using function _buildSqliteDatabase_ ( sources _build_sqlite_database.*_, _split_sql_into_commands.*_, _sql_engine.*_, _sql_lint.*_ ).

> * The SQL is splitted into particular SQL commands (comment blocks are skipped) - at the same time the next command is taken.
> * The just taken SQL command is pushed into SQL engine _SqlEngine_. The engine executes command regarding variables, assertions and assignments. But in case of view creation the correctness of accompanying SELECT is additionally checked in special manner, because SQLite does not check it itself as early as needed.
> * After executing the SQL command the lint is executed (_SqlLint_) to generate warnings related to common mistakes.
> * The final state of database is check by lint at the end of the process.

5. The ORM mappings resolution against in-memory SQLite database is performed by _resolveOrmMappings_ (sources _resolve_orm_mappings.*_ ) in order to check consistency between database and ORM mappings XML and detect type of fields.
6. The in-memory database is dumped into target file.
7. The target code is generated
> * The C++ source template (so called "metasource") is located in file _[code_gen_template.hpp](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_stub_maker/resources/code_gen_template.hpp)_. But before compilation it is translated by the [prebuild.sh](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_stub_maker/prebuild.sh) script into the _[gen/code_gen_template_i.hpp](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_stub_maker/src/gen/code_gen_template_i.hpp)_ file, that is directly used by compiler. But this step is platform dependent, on Windows it could be managed differently.
> * The C++ metasource contains special macros. The macros are resolved during generation by the _CodeMacroDictionary_ class (_[code_macro_dictionary.cpp](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_stub_maker/src/code_macro_dictionary.cpp)_ file).
> * The example of generated code could be seen here: [db_unit_record.hpp](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_wrapper_tests/src/db_unit_record.hpp). The _IsModifiable_ boolean attribute for _Bindings_ tells if the table/view can be modified. It is _true_ for all tables and views with implemented _INSTEAD OF_ triggers. Otherwise it is _false_.

***
## The deployment and building
The project can be offhand loaded by Eclipse with the CDT add-on. Besides there are two versions [Debug](https://github.com/pbujak/Sqlite-AddOns/tree/main/sqlite_stub_maker/Debug), and [Release](https://github.com/pbujak/Sqlite-AddOns/tree/main/sqlite_stub_maker/Release). In each of them there is a ready _makefile_, that can be used by the "make" tool. But the script [prebuild.sh](https://github.com/pbujak/Sqlite-AddOns/blob/main/sqlite_stub_maker/prebuild.sh) should be used before the actual build to update