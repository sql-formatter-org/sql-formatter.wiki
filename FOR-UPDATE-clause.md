Non-standard additional select clauses in various dialects.

[DB2][]:

    FOR UPDATE [OF column_name [, ...]]

    FOR {READ | FETCH} ONLY

    OPTIMIZE FOR integer {ROW | ROWS}

    FOR {RR [lock_clause] | RS [lock_clause] | CS | UR}

    lock_clause:
        USE AND KEEP {SHARE | UPDATE | EXCLUSIVE} LOCKS

    { WAIT FOR OUTCOME | SKIP LOCKED DATA }

[DB2i][]:

    FOR UPDATE [OF column_name [, ...]]

    FOR READ ONLY

    OPTIMIZE FOR {integer | ALL} {ROW | ROWS}

    FOR {NC | UR | CS [KEEP LOCKS] | RS [lock_clause] | RR [lock_clause]}

    lock_clause:
        USE AND KEEP EXCLUSIVE LOCKS

    { WAIT FOR OUTCOME | SKIP LOCKED DATA | USE CURRENTLY COMMITTED }

[Oracle][]:

    FOR UPDATE
      [OF identifier {"," ... }]
      [NOWAIT | WAIT integer | SKIP LOCKED]

[Postgres][]:

    FOR {UPDATE | NO KEY UPDATE | SHARE | KEY SHARE}
      [OF table_name [, ...]] [NOWAIT | SKIP LOCKED] [...]

TODO: Research whether this syntax is also supported by some other SQL dialects besides Oracle.

[db2]: https://www.ibm.com/docs/en/db2/11.5?topic=statement-update-clause
[db2i]: https://www.ibm.com/docs/en/i/7.5?topic=statement-update-clause
[oracle]: https://docs.oracle.com/database/121/SQLRF/statements_10002.htm#i2126016
[postgres]: https://www.postgresql.org/docs/current/sql-select.html