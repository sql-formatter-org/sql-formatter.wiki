Some SQL dialects have special syntax for creating and manipulating Array and Map types.

## Literals

Array literals `[1, "two", 3]`. Supported by:

- [BigQuery][bigquery-literals].
- [ClickHouse][]
- [DuckDB](https://duckdb.org/docs/stable/sql/data_types/list)
- [N1QL][n1ql-literals]

Array literals `ARRAY[1, 2, 3]`. Supported by:

- [BigQuery][bigquery-literals].
- [DB2][db2-literals].
- [DB2i][db2i-literals].
- [DuckDB](https://shell.duckdb.org/)
- [PostgreSQL][postgres-literals].
- [Redshift](https://github.com/sql-formatter-org/sql-formatter/issues/884)
- [Trino][]

Map literals in JSON style `{"foo": 1, "bar": "John"}`. Supported by:

- [ClickHouse][clickhouse-maps]
- [N1QL][n1ql-literals].
- [DuckDB][duckdb-struct]: keys can be `key`, `"key"`, `'key'`.

## Accessors

Array and Map access using square brackets like `arr[1]` and `map['key']`.

Supported by:

- [ClickHouse][clickhouse-access]
- [DB2][]
- [DB2i][]
- [DuckDB][duckdb-struct]<sup>1</sup>
- [Hive][]
- [Spark][]
- [N1QL][]
- [PostgreSQL][]
- [Snowflake][]<sup>2</sup>
- [Trino][]
- [Redshift][]

Array subscript operator `arr[OFFSET(5)]`. Supported by:

- [BigQuery][]

Array slice operator `arr[a:b]`. Supported by:

- [DuckDB][duckdb-list]

Notes:

1. DuckDB also supports a dot syntax to access values of structs.
2. Snowflake also supports a dot syntax to access the values of keys. The first key has to be extracted with `:` after that, `.` can be used to access deeper nested values. 

[bigquery]: https://cloud.google.com/bigquery/docs/reference/standard-sql/operators#array_subscript_operator
[clickhouse]: https://clickhouse.com/docs/sql-reference/syntax#compound
[clickhouse-maps]: https://clickhouse.com/docs/sql-reference/data-types/map
[clickhouse-access]: https://clickhouse.com/docs/sql-reference/operators#access-operators
[hive]: https://cwiki.apache.org/confluence/display/Hive/LanguageManual+UDF#LanguageManualUDF-OperatorsonComplexTypes
[spark]: https://stackoverflow.com/questions/34916038/sparksql-sql-syntax-for-nth-item-in-array
[duckdb-struct]: https://duckdb.org/docs/stable/sql/data_types/struct
[duckdb-list]: https://duckdb.org/docs/stable/sql/data_types/list
[n1ql-literals]: https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datatypes.html#arrays
[n1ql]: https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/nestedops.html#field-selection
[postgresql]: https://www.postgresql.org/docs/current/arrays.html#ARRAYS-ACCESSING
[snowflake]: https://docs.snowflake.com/en/user-guide/querying-semistructured.html#traversing-semi-structured-data
[trino]: https://trino.io/docs/current/functions/array.html
[bigquery-literals]: https://cloud.google.com/bigquery/docs/reference/standard-sql/lexical#array_literals
[postgres-literals]: https://www.postgresql.org/docs/current/arrays.html
[db2]: https://www.ibm.com/docs/en/db2/11.5?topic=expressions-array-element-specification
[db2-literals]: https://www.ibm.com/docs/en/db2/11.5?topic=expressions-array-constructor
[db2i]: https://www.ibm.com/docs/en/i/7.5?topic=expressions-array-element-specification
[db2i-literals]: https://www.ibm.com/docs/en/i/7.5?topic=expressions-array-constructor
[redshift]: https://docs.aws.amazon.com/redshift/latest/dg/query-super.html