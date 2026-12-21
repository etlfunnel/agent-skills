# Examples

**The transport shown below no longer exists.** Every request/event pair here went through `dfshell`, a standalone tool that accepted a hook's Go source as a JSON string (`props.hooks.sourceQuery`, and so on) and compiled it at request time with an embedded interpreter. That tool was deleted from the engine on 2026-12-03 — see [client-folder.md](client-folder.md) for how a hook is actually written and wired today, and the complete worked example there instead of this page, if what you need is "how do I write and wire a hook." What's still likely useful here: the **per-connector row shapes** (what `data` looks like for a given column/field type), since those came from the real connectors the current engine still uses — but they aren't re-verified against the current build, and [connectors.md](../../etlfunnel-connectors/references/connectors.md) is the actively maintained source for connector behavior.

Every output below was captured from a real run of this build against real services (PostgreSQL 15, MySQL 8, SQL Server 2022, Oracle Free 23, MongoDB 6, Redis 7, Elasticsearch 8.10, RabbitMQ 3, Kafka 3.9, Cassandra 4.1, and local files). Requests are shown one per line; the long `run` requests are wrapped here for readability but are one line on the wire. Timestamps and millisecond values differ on your machine. Lines are shortened with `...` where marked.

Event keys are shown in the order they were printed; do not depend on key order.

Every read is described by a source hook, so each `run` request below carries Go source in `props.hooks.sourceQuery`. On the wire it is one JSON string, which makes the lines long. For example the first PostgreSQL pipeline of section 1 carries this hook, unescaped:

```go
package hook

import "etlfunnel/execution/models"

func GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {
	return &models.PostgresSourceQueryOptions{Query: "SELECT 1 AS i, 2.5::numeric AS n, now() AS ts, true AS b, NULL::text AS nothing, ARRAY[1,2] AS arr, 'x'::text AS t"}, nil
}
```

Where a section only lists a pipeline's read (the REST and Cassandra material), the text says what the hook returns. The hook shapes for every connector are in [connectors.md](connectors.md#reading-the-source-hook).

Sections 1 to 4 and 6 to 15 were captured before `flow_done` gained `rowsRead`, `rowsBacklog`, `rowsRejected` and `rowsFailed`, so their `flow_done` lines show only the older fields. A current build adds those four counters to every `flow_done` the engine reports; ignore fields you do not need. Sections 5 and 16 show the current shape.

## 1. Register, list, run across two kinds of source

```json
{"id":"1","cmd":"register","name":"pg","type":3,"config":{"connectToReplica":false,"username":"test","password":"test","host":"localhost","database":"testdb","sslMode":"disable","port":5433}}
{"id":"2","cmd":"register","name":"files","type":13,"config":{"directory":"/data"}}
{"id":"3","cmd":"list"}
{"id":"r1","cmd":"run","flows":[
  {"name":"db","source":"pg","pipelines":[{"name":"types","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT 1 AS i, 2.5::numeric AS n, now() AS ts, true AS b, NULL::text AS nothing, ARRAY[1,2] AS arr, 'x'::text AS t\"}, nil\n}"}}}]},
  {"name":"csv","source":"files","pipelines":[{"name":"people","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateScan(p *models.CSVSourceScan) (*models.CSVSourceScanOptions, error) {\n\treturn &models.CSVSourceScanOptions{Files: []string{\"people.csv\"}}, nil\n}"}}}]}
]}
```

Events:

```json
{"id":"1","type":"done","v":1}
{"id":"2","type":"done","v":1}
{"id":"3","sources":[{"name":"files","type":13},{"name":"pg","type":3}],"type":"list","v":1}
{"id":"3","type":"done","v":1}
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"people","data":{"id":"1","name":"ann"}}
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"people","data":{"id":"2","name":"bob"}}
{"v":1,"id":"r1","type":"row","flow":"db","pipeline":"types","data":{"arr":[1,2],"b":true,"i":1,"n":2.5,"nothing":null,"t":"x","ts":"2026-09-30T20:42:28.532746+05:30"}}
{"durationMs":2,"endReason":"success","firstRowMs":2,"flow":"db","id":"r1","pipeline":"types","rows":1,"streamMs":0,"type":"flow_done","v":1}
{"durationMs":0,"endReason":"success","firstRowMs":0,"flow":"csv","id":"r1","pipeline":"people","rows":2,"streamMs":0,"type":"flow_done","v":1}
{"exitCode":0,"id":"r1","status":"ok","type":"done","v":1}
```

What to notice:

- The CSV flow's rows came before the database flow's: flows run in parallel and their rows interleave. Separate them with `flow` and `pipeline`.
- Keys inside `data` are alphabetical (`arr, b, i, n, nothing, t, ts`), not the order of the SELECT.
- The PostgreSQL row shows numbers, a boolean, a `null`, an array, and a timestamp as text with the zone offset of the machine.
- CSV values are text (`"1"`, not `1`).
- `list` shows names and types only; sources sorted by name.
- The run's `done` carries `status` and `exitCode`; the others do not.

## 2. Several pipelines: fast, slow, empty, failing

One flow, four pipelines on the same source:

```json
{"id":"r1","cmd":"run","flows":[{"name":"f","source":"pg","pipelines":[
  {"name":"fast","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT g FROM generate_series(1,3) g\"}, nil\n}"}}},
  {"name":"slow","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT g, pg_sleep(0.5) FROM generate_series(1,4) g\"}, nil\n}"}}},
  {"name":"empty","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT 1 WHERE false\"}, nil\n}"}}},
  {"name":"bad","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT * FROM no_such_table\"}, nil\n}"}}}]}]}
```

Events (rows omitted):

```json
{"code":"EF-E638","detail":"ERROR: relation \"no_such_table\" does not exist (SQLSTATE 42P01)","flow":"f","id":"r1","message":"failed to execute query","pipeline":"bad","type":"error","v":1}
{"durationMs":10,"endReason":"success","firstRowMs":10,"flow":"f","id":"r1","pipeline":"fast","rows":3,"streamMs":0,"type":"flow_done","v":1,...}
{"durationMs":2020,"endReason":"success","firstRowMs":2020,"flow":"f","id":"r1","pipeline":"slow","rows":4,"streamMs":0,"type":"flow_done","v":1,...}
{"durationMs":1,"endReason":"success","flow":"f","id":"r1","pipeline":"empty","rows":0,"type":"flow_done","v":1,...}
{"durationMs":1,"endReason":"failure","flow":"f","id":"r1","pipeline":"bad","rows":0,"type":"flow_done","v":1,...}
{"exitCode":0,"id":"r1","status":"failed","type":"done","v":1}
```

What to notice:

- `status` is `failed` and `exitCode` is `0`: one pipeline failed while the engine exited cleanly.
- The other three pipelines finished and returned their data.
- `slow` took two seconds, all of it shown as `firstRowMs`, because the four rows arrived only once the query was done.
- `empty` succeeded with 0 rows and has no `firstRowMs` or `streamMs`.

## 3. Cancelling

```json
{"id":"r2","cmd":"run","flows":[{"name":"db","source":"pg","pipelines":[{"name":"slow","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT pg_sleep(30)\"}, nil\n}"}}}]}]}
{"id":"c1","cmd":"cancel","run":"r2"}
```

Sent 1.5 seconds apart. Events:

```json
{"id":"c1","type":"done","v":1}
{"durationMs":1243,"endReason":"cancelled","flow":"db","id":"r2","pipeline":"slow","rows":0,"type":"flow_done","v":1}
{"exitCode":0,"id":"r2","status":"cancelled","type":"done","v":1}
```

`done` for `c1` only means the cancel was accepted. The run then ends itself with `cancelled`. (With some sources an `error` event with `detail` "context canceled" also appears before the `flow_done`.)

Closing the WebSocket connection while a run is active has the same effect on every run that connection started.

## 4. Bad requests and rejected runs

```
not json
{"id":"a"}
{"id":"a2","cmd":"register","name":"x","config":[1]}
{"id":"a4","cmd":"unregister","name":"ghost"}
{"id":"b1","cmd":"run","features":{"execution":{"mode":"weird"}},"flows":[...]}
{"id":"b3","cmd":"run","flows":[{"name":"f","source":"pg","pipelines":[{"name":"q","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"select 1\"}, nil\n}"}}},{"name":"q","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"select 2\"}, nil\n}"}}}]}]}
{"id":"b4","cmd":"run","flows":[{"name":"f",...},{"name":"f",...}]}
{"id":"c1","cmd":"cancel","run":"nothing"}
{"cmd":"run","flows":[{"name":"f","source":"pg","pipelines":[{"name":"q","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"select 1\"}, nil\n}"}}}]}]}
```

Events (in the same order):

```json
{"code":"SH001","id":"","message":"invalid request: invalid character 'o' in literal null (expecting 'u')","type":"error","v":1}
{"code":"SH001","id":"a","message":"unknown command \"\"","type":"error","v":1}
{"code":"SH001","id":"a2","message":"register requires name and an object config","type":"error","v":1}
{"code":"SH002","id":"a4","message":"source \"ghost\" is not registered","type":"error","v":1}
{"code":"SH001","id":"b1","message":"unknown execution mode \"weird\": use all_parallel, optimal_parallel or sequential","type":"error","v":1}
{"id":"b1","status":"failed","type":"done","v":1}
{"code":"SH013","id":"b3","message":"duplicate pipeline name \"q\" in flow \"f\"","type":"error","v":1}
{"id":"b3","status":"failed","type":"done","v":1}
{"code":"SH004","id":"b4","message":"duplicate flow name \"f\"","type":"error","v":1}
{"id":"b4","status":"failed","type":"done","v":1}
{"code":"SH003","id":"c1","message":"no active run \"nothing\"","type":"error","v":1}
{"code":"SH001","id":"","message":"run requires an id","type":"error","v":1}
```

What to notice:

- The session carries on after every one of these.
- Unparseable input and a `run` without `id` answer with `id` `""`.
- A rejected `run` is always `error` followed by `done` with `"status":"failed"` and no `exitCode`.
- An unregistered source in a `run`:

```json
{"code":"SH002","id":"9","message":"source \"nope\" is not registered","type":"error","v":1}
{"id":"9","status":"failed","type":"done","v":1}
```

- A source with a type the tool cannot read (`0` when `type` was forgotten, or `24`):

```json
{"code":"SH005","id":"r2","message":"source \"agent\" has connector type 24, which does not support ad-hoc queries","type":"error","v":1}
{"id":"r2","status":"failed","type":"done","v":1}
```

- Scopes: a source registered in scope `acme` is invisible to a `default`-scope run (`b5` got `SH002`); the same run with `"scope":"acme"` finds it. `list` with `"scope":"acme"` shows only that scope's names.
- An empty `flows` array is accepted: `{"id":"b2","cmd":"run","flows":[]}` ends `{"exitCode":0,"id":"b2","status":"ok","type":"done","v":1}`.

## 5. Connection failures (no `error` code, `flow_done` with zero counters)

Four sources with a closed port, a wrong password, a missing database, and a config missing its fields, each read by one flow:

```json
{"code":"","detail":"failed to connect to `user=test database=testdb`:\n\t[::1]:5999 (localhost): dial error: dial tcp [::1]:5999: connect: connection refused\n\t127.0.0.1:5999 (localhost): dial error: dial tcp 127.0.0.1:5999: connect: connection refused","flow":"a","id":"r1","message":"failed to connect to source database","pipeline":"q","type":"error","v":1}
{"code":"","detail":"failed to connect to `user=test database=testdb`: [::1]:5433 (localhost): failed SASL auth: FATAL: password authentication failed for user \"test\" (SQLSTATE 28P01)","flow":"b","id":"r1","message":"failed to connect to source database","pipeline":"q","type":"error","v":1}
{"code":"","detail":"failed to connect to `user=test database=nodb`: [::1]:5433 (localhost): server error: FATAL: database \"nodb\" does not exist (SQLSTATE 3D000)","flow":"c","id":"r1","message":"failed to connect to source database","pipeline":"q","type":"error","v":1}
{"code":"","detail":"cannot parse `user=test password=xxxxx host= port=0 dbname= sslmode=`: invalid port (outside range)","flow":"d","id":"r1","message":"failed to connect to source database","pipeline":"q","type":"error","v":1}
{"durationMs":226,"endReason":"failure","flow":"a","id":"r1","pipeline":"q","rows":0,"rowsBacklog":0,"rowsFailed":0,"rowsRead":0,"rowsRejected":0,"type":"flow_done","v":1}
{"durationMs":1,"endReason":"failure","flow":"b","id":"r1","pipeline":"q","rows":0,"rowsBacklog":0,"rowsFailed":0,"rowsRead":0,"rowsRejected":0,"type":"flow_done","v":1}
{"durationMs":0,"endReason":"failure","flow":"c","id":"r1","pipeline":"q","rows":0,"rowsBacklog":0,"rowsFailed":0,"rowsRead":0,"rowsRejected":0,"type":"flow_done","v":1}
{"durationMs":0,"endReason":"failure","flow":"d","id":"r1","pipeline":"q","rows":0,"rowsBacklog":0,"rowsFailed":0,"rowsRead":0,"rowsRejected":0,"type":"flow_done","v":1}
{"exitCode":0,"id":"r1","status":"failed","type":"done","v":1}
```

What to notice: `code` is the empty string; `detail` says exactly what was wrong; the `flow_done` events have `rows` 0 and `rowsRead` 0 because the engine never got as far as reading (their `durationMs` is the time spent trying to connect); the whole set returned in under half a second.

## 6. A read that fails at setup: a missing queue

RabbitMQ read of a queue that does not exist:

```json
{"id":"r1","cmd":"run","flows":[{"name":"f","source":"rmq","pipelines":[{"name":"p","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQueue(p *models.RabbitMQSourceQueue) (*models.RabbitMQSourceQueueOptions, error) {\n\treturn &models.RabbitMQSourceQueueOptions{QueueName: \"zzq_missing\", DrainToEmpty: true, Ack: models.RabbitMQAckNone}, nil\n}"}}}]}]}
```

```json
{"code":"EF-E643","detail":"queue 'zzq_missing' does not exist or is misconfigured: Exception (404) Reason: \"NOT_FOUND - no queue 'zzq_missing' in vhost '/'\"","flow":"f","id":"r1","message":"RabbitMQ source setup failed","pipeline":"p","type":"error","v":1}
{"durationMs":1,"endReason":"failure","flow":"f","id":"r1","pipeline":"p","rows":0,"type":"flow_done","v":1}
{"exitCode":0,"id":"r1","status":"failed","type":"done","v":1}
```

What to notice: the `error` event names the queue and the broker's reason, and `flow_done` carries `endReason: "failure"` with no rows.

## 7. MySQL: values are typed by column

Table `docs_t(id INT, v VARCHAR(20), t TEXT, d DECIMAL(10,2), dt DATETIME, j JSON, b BLOB, e ENUM('a','b'), f FLOAT, bi BIGINT UNSIGNED, bit1 BIT(1))` with one row, read by `SELECT * FROM docs_t`:

```json
{"v":1,"id":"r1","type":"row","flow":"my","pipeline":"t","data":{"b":"YWJj","bi":18446744073709551615,"bit1":1,"d":"12.50","dt":"2026-01-02 03:04:05","e":"b","f":1.5,"id":1,"j":"{\"a\": 1}","t":"long","v":"hello"}}
```

Text, decimal, date, JSON and enum columns are strings; `b` is a `BLOB` and stays base64 (`abc`). `id`, `f`, `bi` and `bit1` are numbers. See [connectors.md](connectors.md#mysql-1-and-mariadb-2).

## 8. PostgreSQL type surprises

```sql
SELECT '550e8400-e29b-41d4-a716-446655440000'::uuid u, '03:04:05'::time t, '1 day 02:03:04'::interval iv,
       '{{1,2},{3,4}}'::int[][] ia2, 'NaN'::float8 nan, 12345678901234567890.123456789::numeric big, '\xdeadbeef'::bytea by
```

```json
{"big":12345678901234567890.123456789,"by":"3q2+7w==","ia2":[1,2,3,4],"iv":{"Microseconds":7384000000,"Days":1,"Months":0,"Valid":true},"nan":"NaN","t":{"Microseconds":11045000000,"Valid":true},"u":[85,14,132,0,226,155,65,212,167,22,68,102,85,68,0,0]}
```

Cast to `text` in the query (`u::text`, `t::text`, `iv::text`) to get plain strings.

## 9. Files: CSV, JSON, fixed-width, Parquet, Avro, Excel

```json
{"id":"1","cmd":"register","name":"files","type":13,"config":{"directory":"/data"}}
{"id":"r1","cmd":"run","flows":[{"name":"csv","source":"files","pipelines":[
  {"name":"default","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateScan(p *models.CSVSourceScan) (*models.CSVSourceScanOptions, error) {\n\treturn &models.CSVSourceScanOptions{Files: []string{\"a.csv\"}}, nil\n}"}}},
  {"name":"nohdr","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateScan(p *models.CSVSourceScan) (*models.CSVSourceScanOptions, error) {\n\theader := false\n\treturn &models.CSVSourceScanOptions{Files: []string{\"nohdr.csv\"}, HasHeader: &header}, nil\n}"}}},
  {"name":"limit","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateScan(p *models.CSVSourceScan) (*models.CSVSourceScanOptions, error) {\n\treturn &models.CSVSourceScanOptions{Files: []string{\"a.csv\", \"nohdr.csv\"}, RowLimit: 1}, nil\n}"}}},
  {"name":"missing","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateScan(p *models.CSVSourceScan) (*models.CSVSourceScanOptions, error) {\n\treturn &models.CSVSourceScanOptions{Files: []string{\"nope.csv\"}}, nil\n}"}}}]}]}
```

```json
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"default","data":{"id":"1","name":"ann","score":"1.5"}}
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"default","data":{"id":"2","name":"bob","score":""}}
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"nohdr","data":{"col0":"1","col1":"ann"}}
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"nohdr","data":{"col0":"2","col1":"bob"}}
{"v":1,"id":"r1","type":"row","flow":"csv","pipeline":"limit","data":{"id":"1","name":"ann","score":"1.5"}}
{"code":"EF-E606","detail":"open /data/nope.csv: no such file or directory","flow":"csv","id":"r1","message":"CSV read error","pipeline":"missing","type":"error","v":1}
```

Other file formats (one row each, from real files):

```json
{"data":{"big":12345678901234567000,"f":1.5,"id":1,"n":{"x":[1,2]},"name":"ann","nul":null}}     JSON array file (note the big integer)
{"data":{"a":1}}                                                                                  JSON, rootPath "data.items"
{"data":{"amount":"1.5","id":"1","name":"ann","when":"2026-01-02"}}                              Excel (all text)
{"data":{"blob":"xy","id":1,"name":"ann","note":"hello","ok":true,"score":1.5,"tags":["a","b"],"ts":1767323045000}}   Parquet
{"data":{"blob":"eHk=","id":1,"m":{"k":1},"name":"ann","note":null,"score":1.5,"tags":["a"],"ts":"2026-01-02T03:04:05Z"}}  Avro
{"data":{"city":"NY","n":"0012","name":"ann"}}                                                    Fixed-width
```

A wrong reading mode gives a precise error, e.g. an array file read with `"lines":true`:

```json
{"code":"EF-E615","detail":"json: cannot unmarshal array into Go value of type map[string]interface {}","flow":"json","id":"r1","message":"JSON decode error","pipeline":"badlines","type":"error","v":1}
```

## 10. Mongo, Elasticsearch, Cassandra, Redis, Kafka, RabbitMQ

MongoDB, `filter` is optional; `{"collection":"orders"}` and `{"collection":"orders","filter":{}}` both return the documents:

```json
{"data":{"_id":1,"arr":[1,"a"],"big":9007199254740993,"bin":{"Subtype":0,"Data":"eHk="},"d":"2026-01-02T03:04:05Z","dec":"1.25","n":5,"nul":null,"oid":"650000000000000000000001","status":"open","sub":{"x":1}}}
```

Elasticsearch (15 documents in the index):

```
{"index":"docmany","body":{"query":{"match_all":{}}}}                  -> 10 rows  (default page)
{"index":"docmany","body":{"query":{"match_all":{}},"size":100}}       -> 15 rows
{"index":"docmany","body":{"size":0,"aggs":{"a":{"avg":{"field":"age"}}}}} -> 0 rows, status ok
{"index":"docmany","queryType":"SQL","body":{"query":"SELECT COUNT(*) AS c, AVG(age) AS a FROM docmany"}} -> {"a":8,"c":15}
{"index":"docmany","queryType":"SQL","body":{"query":"SELECT age FROM docmany ORDER BY age","fetch_size":4}} -> 4 rows
```

Cassandra, numeric parameter:

```json
{"code":"EF-E604","detail":"can not marshal float64 into int","flow":"cass","id":"r1","message":"CQL iterator error","pipeline":"param","type":"error","v":1}
```

for a hook returning `CassandraSourceQueryOptions{CQL: "SELECT id,name FROM docks.t WHERE id = ?", Parameters: []any{1}}`; with `"parameters":["1"]` it returns `{"id":1,"name":"ann"}`.

Redis (`keys` of different types):

```json
{"data":{"dataType":"hash","key":"h:1","ttlSeconds":-1e-9,"value":{"f1":"v1","f2":"v2"}}}
{"data":{"dataType":"list","key":"l:1","ttlSeconds":-1e-9,"value":["a","b","c"]}}
{"data":{"dataType":"string","key":"user:2","ttlSeconds":3552,"value":"bob"}}
{"data":{"dataType":"zset","key":"z:1","ttlSeconds":-1e-9,"value":[{"Member":"m1","Score":1},{"Member":"m2","Score":2}]}}
```

A stream key (`st:1`) and a missing key in the same `keys` list produced no row and no error.

Kafka (topic `doc.t1`, messages `k1:{"a":1}` and `k2:plain text`):

```json
{"data":{"headers":{},"key":"k1","offset":0,"partition":1,"topic":"doc.t1","value":{"a":1}}}
{"data":{"headers":{},"key":"k2","offset":1,"partition":1,"topic":"doc.t1","value":"plain text"}}
{"durationMs":52639,"endReason":"success","firstRowMs":3120,"rows":2,"streamMs":503,...}
```

RabbitMQ (queue `docq` with three messages; with the default `ack` the messages stay in the queue):

```json
{"data":{"body":"msg1","contentType":"text/plain","exchange":"","headers":{"h":"v"},"routingKey":"docq"}}
```

## 11. Oracle and SQL Server

Oracle (`SELECT 1 a, 2.5 b, 'x' c, TO_DATE(...) d, NULL f, HEXTORAW('DEADBEEF') h ... FROM dual`): numbers as strings, NULL as empty string, upper-case keys.

```json
{"A":"1","B":"2.5","C":"x","D":"2026-01-02T03:04:05Z","E":"2026-01-02T03:04:05Z","F":"","G":"cl","H":"3q2+7w==","I":"12345678901234567890","Mixed":"x"}
```

SQL Server:

```json
{"a":1,"b":"2.50","c":"x","d":"2026-01-02T00:00:00Z","e":"2026-01-02T03:04:05Z","f":null,"g":true,"h":"3q2+7w==","i":"550e8400-e29b-41d4-a716-446655440000","j":9223372036854775807,"k":1.5,"l":"03:04:05","m":"12.3400","n":"2026-01-02T03:04:05+05:30","o":"<a/>"}
```

`b` (decimal 2.50) and `m` (money 12.34) are strings, `i` is a canonical GUID and `l` is the time alone. `h` (`varbinary`) stays base64.

## 12. REST API

Against a local server (base URL `http://127.0.0.1:8099`):

```json
pipeline "arr": the hook returns RESTAPISourcePaginateOptions{Path: "/arr", MaxPages: 1}; server returns [{"id":1},{"id":2},3,"x"]
{"data":{"id":1}}   {"data":{"id":2}}   {"data":{"value":3}}   {"data":{"value":"x"}}
pipeline "post": the hook returns RESTAPISourcePaginateOptions{Path: "/post", Method: "POST", Body: map[string]any{"k": []any{1, 2}}, MaxPages: 1}
{"data":{"ct":"application/json","got":{"k":[1,2]}}}
pipeline "fail": the hook returns RESTAPISourcePaginateOptions{Path: "/fail", MaxPages: 1}
{"code":"EF-E653","detail":"HTTP 404: {\"error\": \"nope\"}","flow":"api","id":"r1","message":"failed to extract records from paginate response","pipeline":"fail","type":"error","v":1}
pipeline "nolead": the hook returns RESTAPISourcePaginateOptions{Path: "arr", MaxPages: 1}
{"code":"EF-E652","detail":"parse \"http://127.0.0.1:8099arr\": invalid port \":8099arr\" after host","flow":"api","id":"r1","message":"REST API paginate request failed","pipeline":"nolead","type":"error","v":1}
```

## 13. Reading from three systems at once

```json
{"id":"r1","cmd":"run","features":{"execution":{"mode":"optimal_parallel"}},"flows":[
  {"name":"orders","source":"pg","pipelines":[{"name":"q","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT g AS id, 'open' AS status FROM generate_series(1,2) g\"}, nil\n}"}}}]},
  {"name":"events","source":"kafka","pipelines":[{"name":"q","props":{"hooks":{"sourceQuery":"package hook\nimport (\n\t\"fmt\"\n\t\"time\"\n\t\"etlfunnel/execution/models\"\n\tsarama \"github.com/IBM/sarama\"\n)\nfunc GenerateSubscription(p *models.KafkaSourceSubscribe) (*models.KafkaSourceSubscriptionOptions, error) {\n\treturn &models.KafkaSourceSubscriptionOptions{Topics: []string{\"doc.t1\"}, GroupID: fmt.Sprintf(\"adhoc-%d\", time.Now().UnixNano()), InitialOffset: sarama.OffsetOldest, DrainToEnd: true}, nil\n}"}}}]},
  {"name":"cache","source":"cache","pipelines":[{"name":"q","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateKeys(p *models.RedisSourceKeys) (*models.RedisSourceKeysOptions, error) {\n\treturn &models.RedisSourceKeysOptions{SpecificKeyList: []string{\"user:1\"}}, nil\n}"}}}]}]}
```

```json
{"v":1,"id":"r1","type":"row","flow":"cache","pipeline":"q","data":{"dataType":"string","key":"user:1","ttlSeconds":-1e-9,"value":"alice"}}
{"v":1,"id":"r1","type":"row","flow":"orders","pipeline":"q","data":{"id":1,"status":"open"}}
{"v":1,"id":"r1","type":"row","flow":"orders","pipeline":"q","data":{"id":2,"status":"open"}}
{"v":1,"id":"r1","type":"row","flow":"events","pipeline":"q","data":{"headers":{},"key":"k1","offset":0,"partition":1,"topic":"doc.t1","value":{"a":1}}}
{"v":1,"id":"r1","type":"row","flow":"events","pipeline":"q","data":{"headers":{},"key":"k2","offset":1,"partition":1,"topic":"doc.t1","value":"plain text"}}
{"durationMs":8,"endReason":"success","firstRowMs":8,"flow":"orders","id":"r1","pipeline":"q","rows":2,"streamMs":0,"type":"flow_done","v":1}
{"durationMs":52648,"endReason":"success","firstRowMs":3129,"flow":"events","id":"r1","pipeline":"q","rows":2,"streamMs":511,"type":"flow_done","v":1}
{"durationMs":1,"endReason":"success","firstRowMs":1,"flow":"cache","id":"r1","pipeline":"q","rows":1,"streamMs":0,"type":"flow_done","v":1}
{"exitCode":0,"id":"r1","status":"ok","type":"done","v":1}
```

Each flow names its own source, so one run can read different systems. The three result streams arrive tagged `orders`/`q`, `events`/`q` and `cache`/`q`, nothing joins them, and the run took about as long as the slowest read (Kafka's, about 53 seconds).

## 14. Logs, traces and metrics

Request with `"features":{"logs":{"run":true,"metric":true,"level":"info"}}` and the query `SELECT g FROM generate_series(1,2) g`. Besides the rows:

```json
{"flow":"f","id":"r1","pipeline":"q","sql":"SELECT g FROM generate_series(1,2) g","type":"trace","v":1}
{"entry":{"level":"INFO","timestamp":"2026-09-30T21:25:14.823458+05:30","caller":"pipelinerunner/pipelinerunner.go:145","message":"pipeline complete","pipeline_name":"q","flow_name":"f","scope":"pipeline","rows_source_read":2,"rows_dest_committed":2,"rows_transform_failed":0,"rows_backlog_count":0,"duration_ms":6,"end_reason":"success"},"id":"r1","type":"log","v":1}
{"entry":{"level":"info","ts":"2026-09-30T21:25:14.817225+05:30","msg":"pipeline started","pipeline_name":"q","flow_name":"f","code":"EF-M001","job_pid":0},"id":"r1","type":"metric","v":1}
{"entry":{"level":"info","ts":"2026-09-30T21:25:14.823475+05:30","msg":"pipeline complete","pipeline_name":"q","flow_name":"f","code":"EF-M002","rows_source_read":2,"rows_dest_committed":2,"rows_transform_failed":0,"rows_backlog_count":0,"uptime_ms":6,"end_reason":"success"},"id":"r1","type":"metric","v":1}
```

(other `log` lines omitted). The `metric` events come after the last `row` and before the `flow_done` events.

## 15. Measured parallelism

Four `SLEEP(1)` queries on MySQL (whole-run wall time):

```
1 flow, 4 pipelines, all_parallel         1.3 s
1 flow, 4 pipelines, optimal_parallel     1.3 s
1 flow, 4 pipelines, sequential           4.2 s
```

Each pipeline's own `durationMs` is about 1000 in every case. See [output-and-timing.md](output-and-timing.md#measured-parallelism).

## 16. Writing into a destination

Copy 1000 generated rows into a table of the same registered database. The table `sales_copy(id bigint, amount numeric)` exists. The flow names `destination`, and the pipeline carries two hooks: `props.hooks.sourceQuery` for the read and `props.hooks.destinationQuery` for the write:

```json
{"id":"w1","cmd":"run","flows":[{"name":"copy","source":"pg","destination":"pg","pipelines":[{"name":"p","props":{"hooks":{"sourceQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresSourceQuery) (*models.PostgresSourceQueryOptions, error) {\n\treturn &models.PostgresSourceQueryOptions{Query: \"SELECT g::bigint AS id, (g * 1.5)::numeric AS amount FROM generate_series(1,1000) g\"}, nil\n}","destinationQuery":"package hook\nimport \"etlfunnel/execution/models\"\nfunc GenerateQuery(p *models.PostgresDestQuery) ([]*models.PostgresDestQueryPayload, error) {\n\tvar out []*models.PostgresDestQueryPayload\n\tfor _, r := range p.Records {\n\t\tout = append(out, &models.PostgresDestQueryPayload{Query: \"INSERT INTO sales_copy(id, amount) VALUES ($1, $2)\", Value: []any{r.Data[\"id\"], r.Data[\"amount\"]}})\n\t}\n\treturn out, nil\n}"}}}]}]}
```

The hook, unescaped:

```go
package hook

import "etlfunnel/execution/models"

func GenerateQuery(p *models.PostgresDestQuery) ([]*models.PostgresDestQueryPayload, error) {
	var out []*models.PostgresDestQueryPayload
	for _, r := range p.Records {
		out = append(out, &models.PostgresDestQueryPayload{
			Query: "INSERT INTO sales_copy(id, amount) VALUES ($1, $2)",
			Value: []any{r.Data["id"], r.Data["amount"]},
		})
	}
	return out, nil
}
```

Everything the run returns (no `row` events):

```json
{"durationMs":769,"endReason":"success","firstRowMs":9,"flow":"copy","id":"w1","pipeline":"p","rows":1000,"rowsBacklog":0,"rowsFailed":0,"rowsRead":1000,"rowsRejected":0,"streamMs":760,"type":"flow_done","v":1}
{"exitCode":0,"id":"w1","status":"ok","type":"done","v":1}
```

The table then held 1000 rows whose ids sum to 500500.

**A write that fails.** Same shape, but the statement targets a table that does not exist. The batch is rejected, so `rows` is 0 and `rowsRejected` is 1 even though `rowsRead` is 1:

```json
{"code":"EF-E704","detail":"ERROR: relation \"no_such_table\" does not exist (SQLSTATE 42P01)","flow":"copy","id":"w2","message":"failed to execute batch query","pipeline":"p","type":"error","v":1}
{"code":"EF-E201","detail":"ERROR: relation \"no_such_table\" does not exist (SQLSTATE 42P01)","flow":"copy","id":"w2","message":"failed to consume record at destination","pipeline":"p","type":"error","v":1}
{"durationMs":1,"endReason":"failure","firstRowMs":0,"flow":"copy","id":"w2","pipeline":"p","rows":0,"rowsBacklog":0,"rowsFailed":0,"rowsRead":1,"rowsRejected":1,"streamMs":1,"type":"flow_done","v":1}
{"exitCode":0,"id":"w2","status":"failed","type":"done","v":1}
```

**Rejected before anything starts.**

```json
{"code":"SH014","id":"w3","message":"destination \"ghost\" is not registered","type":"error","v":1}
{"code":"SH001","id":"w4","message":"pipeline \"p\" of flow \"copy\" needs hooks.destinationQuery because the flow has a destination","type":"error","v":1}
{"code":"SH001","id":"w5","message":"pipeline \"p\" of flow \"copy\" sets hooks.destinationQuery but the flow has no destination","type":"error","v":1}
```

Each is followed by `{"id":"...","status":"failed","type":"done","v":1}` with no `exitCode`.
