## Normal identifiers

Most dialects support `[a-zA-Z_]` as first character and `[a-zA-Z0-9_]` as rest of the characters.
The differences from this are listed below:

- [BigQuery][]: single dashes (`-`) can be used, but not at the beginning or end.
- [ClickHouse][]: _(no differences)_
- [DB2][]: first char can be an uppercase letter (a lowercase letter gets converted to uppercase). My testing in [dbfiddle][] shows that `@`, `#`, or `$` characters can be used anywhere inside an identifier.
- [DB2i][]: like DB2. The [IBM i docs][db2lib] state that only the first char can be `@`, `#`, or `$`, but [#550][issue550] suggests that these can also appear after first character.
- [DuckDB][]: additionally `$` after first char.<sup>1</sup>
- [Hive][]: _(no differences)_
- [MariaDB][]: no first-letter restrictions. The characters `[a-zA-Z0-9_$]` and unicode letters are allowed everywhere. Can begin with digit, but can't only contain digits.
- [MySQL][]: same as MariaDB.
- [N1QL][]: _(no differences)_
- [PL/SQL][]: can't start with `_`. Allows `$`, `#` in rest of the identifier.
- [PostgreSQL][]: additionally `$` after first char. Also unicode letters are allowed.
- [Redshift][]: also unicode letters are allowed. `#` is allowed as the first char of [temporary table names][redshift-temp].
- SingleStoreDB: Same as MariaDB.<sup>5</sup>
- [Snowflake][]: additionally `$` after first char allowed.
- [Spark][]: no first-letter restrictions. The characters `[a-zA-Z0-9_]` are allowed everywhere. Can begin with digit, but can't only contain digits. _The docs are confusing..._
- [SQLite][sqlite-syntax-pdf]: _(no differences)_
- [TiDB][]: Same as MySQL and MariaDB.
- [Transact-SQL][]: `@` and `#` are allowed as first chars plus `$` in the rest. Also unicode letters are allowed.
  Though the beginning `@` signifies a local variable or parameter and `#` a temporary table or procedure.
- [Trino][]: _(no differences)_<sup>4</sup>

Notes:

1. Tested DuckDB syntax on their playground: https://shell.duckdb.org/


## Delimited identifiers

SQL standard specifies double-quotes `".."` for delimited identifiers.
There is a considerable variation in implementations:

- `` `..` `` [BigQuery][]
- `".."`, `` `..` `` [ClickHouse][] (repeated `"`, `` ` `` or backslash used for escaping)
- `".."` [DB2][] (repeated `"` used for escaping)
- `".."` [DB2i][] It seems that escaping is not supported. Also a single quote `'` can be configured for quoting.
- `".."` [DuckDB][] (repeated `"` used for escaping)
- `` `..` `` [Hive][] (repeated `` ` `` used for escaping)
- `` `..` ``, (`".."`<sup>1</sup>, `[..]`<sup>2</sup>) [MariaDB][] (repeated `` ` `` used for escaping)
- `` `..` ``, (`".."`<sup>1</sup>) [MySQL][] (repeated `` ` `` used for escaping)
- `` `..` `` SingleStoreDB<sup>5</sup>
- `` `..` `` [N1QL][]
- `".."` [PL/SQL][pl/sql-quotes] (escaping of quotes is not supported)
- `".."`, `U&".."` [PostgreSQL][] (repeated `"` used for escaping)
- `".."` [Redshift][] (repeated `"` used for escaping)
- `".."` [Snowflake][] (repeated `"` used for escaping)
- `` `..` `` [Spark][] (repeated `` ` `` used for escaping)
- `".."`, `` `..` ``, `[..]` [SQLite][sqlite-keywords] (repeated `"` or `` ` `` used for escaping)
- `` `..` ``, (`".."`<sup>1</sup>) [TiDB][] (repeated `` ` `` used for escaping)
- `".."`<sup>3</sup>, `[..]` [Transact-SQL][] (repeated `"` or `]` used for escaping)
- `".."`<sup>4</sup> [Trino][] (repeated `"` used for escaping)

Notes:

1. when ANSI_QUOTES mode enabled
2. when MSSQL mode enabled
3. unless QUOTED_IDENTIFIER option has been set OFF
4. Trino grammar lists `` `..` ``-quoted identifiers and identifiers starting with number, only to print an error message saying: these aren't supported.
5. Tested SingleStoreDB syntax manually. Haven't found any documentation for these low-level details.

[bigquery]: https://cloud.google.com/bigquery/docs/reference/standard-sql/lexical
[clickhouse]: https://clickhouse.com/docs/sql-reference/syntax#identifiers
[db2]: https://www.ibm.com/docs/en/db2/11.5?topic=elements-identifiers
[db2lib]: https://jazz.net/sandbox01-clmhelp/index.jsp?topic=%2Fcom.ibm.team.scm.doc%2Ftopics%2Fr_RTCp_libraryparms.html
[db2i]: https://www.ibm.com/docs/en/i/7.5?topic=identifiers-sql
[issue550]: https://github.com/sql-formatter-org/sql-formatter/issues/550
[hive]: https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=27362034#LanguageManualDDL-AlterColumn
[mariadb]: https://mariadb.com/kb/en/identifier-names/
[mysql]: https://dev.mysql.com/doc/refman/8.0/en/identifiers.html
[n1ql]: https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/identifiers.html
[pl/sql]: https://docs.oracle.com/database/121/LNPLS/fundamentals.htm#LNPLS99973
[pl/sql-quotes]: https://docs.oracle.com/cd/B19306_01/server.102/b14200/sql_elements008.htm
[postgresql]: https://www.postgresql.org/docs/current/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS
[redshift]: https://docs.aws.amazon.com/redshift/latest/dg/r_names.html
[redshift-temp]: https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_TABLE_NEW.html
[snowflake]: https://docs.snowflake.com/en/sql-reference/identifiers-syntax.html
[spark]: https://spark.apache.org/docs/latest/sql-ref-identifier.html
[sqlite-keywords]: https://www.sqlite.org/lang_keywords.html
[sqlite-syntax-pdf]: https://www.pearsonhighered.com/assets/samplechapter/0/6/7/2/067232685X.pdf
[tidb]: https://docs.pingcap.com/tidb/stable/schema-object-names
[transact-sql]: https://docs.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers?view=sql-server-ver15
[trino]: https://github.com/trinodb/trino/blob/ca7dcaa873b9dd24185e9a69cecdd1dd8717694c/core/trino-parser/src/main/antlr4/io/trino/sql/parser/SqlBase.g4#L1175-L1189
[dbfiddle]: https://dbfiddle.uk
[duckdb]: https://duckdb.org/docs/stable/sql/dialect/keywords_and_identifiers