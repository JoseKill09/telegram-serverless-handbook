# The database: what bites

Official: <https://core.telegram.org/bots/serverless.md#the-database>. Drizzle-like DSL from `sdk/db`, SQLite underneath, one database per bot.

## Measured limits (CLI 0.3.0)

Measured on 2026-12-17 against a throw-away test bot with its own lab tables (dropped afterwards through `.deprecated()` + `migrate --yes`). All ✅ unless marked.

| Item | Result | Literal error |
|---|---|---|
| Bound parameters per statement | **4,095** (4,096 fails). A multi-row `insert().values([...])` of 455 rows × 9 columns (4,095) passes, 456 rows (4,104) fails; a raw query with 4,095 named parameters passes | `Run error` (no detail, 0 ms) |
| Rows **read** by one statement | **50,000** (`LIMIT 50000` passes, 50,001 fails). A full `SELECT sum(...)` over 160,000 rows fails; `count(*)` over 160,000 rows passes (answered from the index). Recursive CTE rows count too: ≈ 25,000 generated rows already hit it | `Sqlite query rows_read limit exceeded` |
| Rows **written** by one statement | **10,000** (10,000 passes, 10,001 fails), index entries not counted | `Sqlite query rows_written limit exceeded` |
| Cumulative per invocation | no cap found: 10 statements × 10,000 inserts (100,000 rows, even 10 MB each) in one run passed, as did 5,000 small statements in one run. Chunk big jobs into statements below the row limits | — |
| Text / blob value | **1,048,576 bytes** each (1 MiB passes, 1 MiB + 1 byte fails). A request bigger than ≈ 1.5–2 MiB overall is rejected before SQLite | `Sqlite string is too long: max 1048576 bytes`; `Max serialized size reached` (≥ 2 MiB) |
| Rows in a table | no row cap found; 370,000 rows of ≈ 1,040 B fit. Insert/delete in batches of ≤ 10,000 rows (delete with `WHERE id IN (SELECT id … LIMIT 5000)` in a loop: 160,000 rows in 33 statements, 1.3 s) | — |
| Database size | **full at ≈ 370,000 × 1,040 B rows (≈ 380 MB of data, ≈ 480–510 MiB of pages)**; probably a 512 MiB cap ❓ (exact value unknown, `PRAGMA page_count` is blocked). Deleting still works while full; right after emptying the table a 10,000-row insert passed, but **five days later (2026-12-22), with the table dropped and ≈ 30 rows left in the whole database, writes were still refused**: `CREATE TABLE` and a 10-row insert of 1 KB rows → `database or disk is full`, a 1,600-row insert → `Sqlite database size limit exceeded`; only a tiny one-row insert passed. There is no `VACUUM` and no reset command, so **hitting the cap can leave a bot's database unusable** | `Sqlite query failed (commit) [13] database or disk is full`; `Sqlite database size limit exceeded` |
| Queries per invocation | 5,000 sequential `db.get` in 10.4 s (≈ 2 ms each), no cap found (the 30 s wall is the limit) | — |
| Latency | simple query ≈ 2 ms; 10,000-row `INSERT … SELECT` ≈ 100 ms; primary-key lookup 2 ms; indexed count of 10,000 rows 9 ms | — |
| **Transactions** | **None.** `BEGIN` / `ROLLBACK` are refused, there is no `db.transaction` / `db.batch`, and each statement commits on its own. A multi-statement string is rejected as a whole. One multi-row `INSERT`, `INSERT … SELECT` or `UPDATE` **is atomic**: a duplicate in the third row left zero rows inserted | `Failed to prepare query [23] not authorized`; `Tail of the query is ignored: …` |
| Unique index / constraint | enforced; `onConflictDoNothing().returning()` → `[]`; `onConflictDoUpdate({ target, set }).returning()` → the row | `Sqlite query failed [2067] UNIQUE constraint failed: lab_t2.k` |
| `NOT NULL` | enforced | `Sqlite query failed [1299] NOT NULL constraint failed: lab_t1.tag` |
| Declared index use | `EXPLAIN QUERY PLAN` → `SEARCH … USING INDEX` (the index is used) | — |
| Missing table / column / syntax | | `Failed to prepare query [1] no such table: x`; `… no such column: x`; `… near "selec": syntax error` |
| Raw DDL at runtime | `db.run('CREATE TABLE lab_raw (x INTEGER)')`, insert and `DROP TABLE` **work** (the table is invisible to the schema; `migrate` lists it as `not in schema`). Do not rely on it: declare tables in `schema.js` | — |
| Blocked SQL | every `PRAGMA` (read or write), `sqlite_version()`, `sqlite_compileoption_used()`, `load_extension`, `ATTACH`, `CREATE VIRTUAL TABLE` (FTS5), `CREATE TEMP TABLE`, `VACUUM` | `Failed to prepare query [23] not authorized`; `… not authorized to use function: x`; `VACUUM is not supported for this storage mode` |
| Allowed SQL | `ANALYZE` (creates a `sqlite_stat1` table; `DROP TABLE sqlite_stat1` works), `json_extract`, `randomblob`, recursive CTEs, `RETURNING`, `sqlite_master` reads | — |
| `countDistinct` | not exported by `sdk/db` (2026-12-22): one bad named import breaks every module that imports that file; use ``sql`count(DISTINCT x)` `` | `SyntaxError: The requested module 'sdk/db' does not provide an export named 'countDistinct'` |
| `LIKE … ESCAPE '\'` in a `sql` template | the JS template literal eats the backslash (2026-12-22): write `ESCAPE '\\'` in the source (the fix itself was not run ❓) | `ESCAPE expression must be a single character` |
| `sql` import | `sql` is **not** exported from `'sdk'`: `import { sql } from 'sdk/db'` | `SyntaxError: The requested module 'sdk' does not provide an export named 'sql'` |
| Positional parameters | `db.get('… ?,?', [1,2])` failed with `Run error`; use named ones (`:p0`) with an object | — |

`migrate` facts seen in the same session: a project whose deployed schema lacks the tables that already exist in the database shows each as `?  <name>  not in schema`; `migrate --safe` and `migrate --yes` only add or drop what is declared (the `?` ones got a `Note: Not in schema. Update tgcloud/schema.js, or mark as deprecated to remove.` and were left alone). `.deprecated('reason')` on a table (`table(...).deprecated('…')`) shows as `✗ drop table` in `--dry-run` and `migrate --yes` drops it. A deployed `schema.js` can then be deleted again with a plain `push` after moving it away locally.

## Query builder gotchas (verified with CLI 0.2.0)

- **Every call is a Promise**: `.all()`, `.get()`, `.values()`, `.run()`, `db.$count()`, `db.run/all/get`. Forgetting `await` gives you a Promise object, not rows.
- **`.returning().run()` returns an array** of rows: `const [row] = await db.insert(t).values(v).returning().run();`
- **`desc()` / `asc()` with a `sql` fragment produce invalid SQL** (`no such column: "undefined"`). Write the direction inside the fragment instead:
  ```js
  .orderBy(sql`COALESCE(${t.answeredAt}, ${t.created}) DESC`)   // ✅
  .orderBy(desc(sql`COALESCE(...)`))                              // ❌
  ```
- Raw `sql` queries are not bound to a table: booleans come back as `0/1`, JSON as text, timestamps as numbers.
- `db.all(sql\`…\`)` keys rows by column name — alias your columns (`AS n`) and beware of duplicate names in joins (use `db.values`).
- `onConflictDoNothing().returning().run()` returns `[]` when the row already existed — a handy atomic "claim" (e.g. "am I the first update of this album?").
- An `update(...).where(...).returning().run()` returns the changed rows: use its length to know whether a conditional update (e.g. `status = 'open'`) matched — useful to avoid double processing when two people press the same button.
- Batch inserts are a single statement: chunk big lists (SQLite variable limit).
- `json_extract()` works in raw SQL against `json()` columns (they are stored as TEXT).

## Schema and migrations

- `push` uploads `schema.js` but **never** changes the database. Run `migrate` afterwards (or `migrate --local` before the first push).
- Adding tables/columns/indexes = **safe**. Applied with `migrate --safe`.
- Removing something: mark it **`.deprecated('reason')`** (table, column or index), push, then `migrate --yes` (each drop is a "warning"). Deleting the declaration alone drops nothing — the table shows up as `?  not in schema`. After the drop succeeds, remove the declaration.
- Changing a column type is **manual**: create a new column/table, copy, swap — with `db.run()`.
- Foreign keys: `.references()` / `foreignKey()` **throw at declaration**; the schema won't deploy. Use plain integer columns and keep integrity in code (delete children before parents).
- A multi-column unique index: `uniqueIndex('uq_x').on(t.a, t.b)` works.

## Patterns

- Per-user data in a multi-user bot: add a `tenant_id` (the Telegram user ID) to every table and index it; always filter by it.
- Key/value settings: a `settings` table with `key` primary key and a `json()` value; upsert with `onConflictDoUpdate`.
- Per-user preferences: a `json()` column `prefs` on the users table, merged with defaults in code.
