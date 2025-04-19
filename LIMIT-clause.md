[SQL standard][] does not define a LIMIT or OFFSET clause.

Every dialect however supports either `LIMIT OFFSET` or `OFFSET FETCH` syntax.

[BigQuery][]:

    LIMIT count [OFFSET offset]

[DB2][]:<sup>1</sup>

    LIMIT count [OFFSET offset]
    LIMIT offset, count

    [OFFSET count {ROW | ROWS}]
    [FETCH NEXT count {ROW | ROWS} ONLY]

[DB2i][]:<sup>1</sup>

    LIMIT count [OFFSET offset]
    LIMIT offset, count

    [OFFSET count {ROW | ROWS}]
    [FETCH {FIRST | NEXT} count {ROW | ROWS} ONLY]

[DuckDB][]:

    LIMIT count [OFFSET offset]

The LIMIT value can also be expressed as a percentage, like `LIMIT 10%`.

[Hive][]:

    LIMIT [offset ","] count

[MariaDB][] support three forms:

    LIMIT [offset ","] count

    LIMIT count OFFSET offset [ROWS EXAMINED rows_limit]

    [OFFSET offset { ROW | ROWS }]
    [FETCH { FIRST | NEXT } [count] { ROW | ROWS } { ONLY | WITH TIES }]

[MySQL][] supports two forms:

    LIMIT [offset ","] count

    LIMIT count OFFSET offset

[N1QL][]:

    [LIMIT count]
    [OFFSET offset]

[PL/SQL][]:

    [OFFSET offset {ROW | ROWS}]
    [FETCH { FIRST | NEXT } [count | percent PERCENT] { ROW | ROWS } { ONLY | WITH TIES }]

[PostgreSQL][] supports two forms:

    [LIMIT {count | ALL}]
    [OFFSET offset]

    [OFFSET offset {ROW | ROWS}]
    [FETCH { FIRST | NEXT } [ count ] { ROW | ROWS } { ONLY | WITH TIES }]

[Redshift][]:

    [LIMIT {count | ALL}]
    [OFFSET offset]

[SingleStoreDB][] supports two forms:

    LIMIT [offset ","] count

    LIMIT count OFFSET offset

[Snowflake][] supports two forms:

    LIMIT count [OFFSET offset]

    [OFFSET offset {ROW | ROWS}]
    FETCH [{FIRST | NEXT}] count [{ROW | ROWS}] [ONLY]

[Spark][]:

    LIMIT {count | ALL}

[SQLite][] supports two forms:

    LIMIT [offset ","] count

    LIMIT count OFFSET offset

[TiDB][] supports two forms:

    LIMIT [offset ","] count

    LIMIT count OFFSET offset

    [FETCH { FIRST | NEXT } [count] { ROW | ROWS } ONLY]

[Transact-SQL][]:

In older versions the only way is to use `TOP` syntax:

    SELECT TOP count * FROM table

Starting with [SQL Server 2012][], one can use the `OFFSET FETCH` syntax:

    OFFSET offset {ROW | ROWS}
    [FETCH {FIRST | NEXT} count {ROW | ROWS} ONLY]

[Trino][] supports two forms:

    [OFFSET offset [ROW | ROWS]]
    LIMIT count

    [OFFSET offset [ROW | ROWS]]
    FETCH {FIRST | NEXT} count {ROW | ROWS} {ONLY | WITH TIES}

Notes:

1. DB2 and DB2i syntax diagrams don't mention the LIMIT clause, but it is mentioned at the bottom of the page as an alternative supported syntax.

[sql standard]: https://jakewheat.github.io/sql-overview/sql-2008-foundation-grammar.html#query-specification
[bigquery]: https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax#limit_and_offset_clause
[db2]: https://www.ibm.com/docs/en/db2/11.5?topic=subselect-fetch-clause
[db2i]: https://www.ibm.com/docs/en/i/7.5?topic=subselect-fetch-clause
[duckdb]: https://duckdb.org/docs/stable/sql/query_syntax/limit
[hive]: https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Select#LanguageManualSelect-LIMITClause
[mariadb]: https://mariadb.com/kb/en/select/
[mysql]: https://dev.mysql.com/doc/refman/8.0/en/select.html
[n1ql]: https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/select-syntax.html#limit-clause
[pl/sql]: https://docs.oracle.com/database/121/SQLRF/statements_10002.htm#BABBADDD
[postgresql]: https://www.postgresql.org/docs/current/sql-select.html
[redshift]: https://docs.aws.amazon.com/redshift/latest/dg/r_SELECT_synopsis.html
[singlestoredb]: https://docs.singlestore.com/managed-service/en/reference/sql-reference/data-manipulation-language-dml/select.html
[snowflake]: https://docs.snowflake.com/en/sql-reference/constructs/limit.html
[spark]: https://spark.apache.org/docs/latest/sql-ref-syntax-qry-select.html
[sqlite]: https://www.sqlite.org/lang_select.html
[tidb]: https://docs.pingcap.com/tidb/stable/sql-statement-select
[transact-sql]: https://stackoverflow.com/questions/603724/how-to-implement-limit-with-sql-server
[sql server 2012]: https://docs.microsoft.com/en-us/previous-versions/sql/sql-server-2012/ms188385(v=sql.110)?redirectedfrom=MSDN
[trino]: https://github.com/trinodb/trino/blob/c7b26825218d5d11e9469984977dee6856f362ff/core/trino-parser/src/main/antlr4/io/trino/sql/parser/SqlBase.g4#L212
