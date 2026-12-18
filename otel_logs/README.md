# otel_logs OpenSearch Benchmark Workload

This workload loads OpenTelemetry logs and spans into two indices and runs 45 observability queries in PPL
against them: 44 queries (`q01`-`q44`) and one request-path baseline (`q00`, 100 timestamps, no sort). The data,
the index bodies and the query texts come from the obench W1 workload (generator `obgen`), which models the
OpenTelemetry Demo ("Astronomy Shop") amplified to a 7-day, multi-region Kubernetes fleet.

The index bodies default to the composite format (Parquet primary, Lucene secondary) of the OpenSearch Optimized
engine. Set `parquet_enabled_index` to `false` for a stock OpenSearch cluster.

## Corpus

> **TODO:** `base-url`, `document-count`, `compressed-bytes` and `uncompressed-bytes` in `workload.json` are
> placeholders (`https://example.com/...`, `1000`). Replace them once the corpus files are built and hosted.

One corpus, `otel_logs`, with two files, one per index:

| file | target index | content |
|---|---|---|
| `logs.json.bz2` | `otel-logs` (`logs_index_name`) | one log record per line |
| `spans.json.bz2` | `otel-spans` (`spans_index_name`) | one span per line |

Each line is one document source in the shape of the index body (no bulk action line), for example
`{"@timestamp":"2026-01-01T00:00:02.792000000Z","traceId":"…","spanId":"…","severity.number":0,"body":"…",`
`"service_name":"frontend-proxy","resource":{"attributes":{…}},"attributes":{…}}`. Lines should be in ascending
timestamp order. The two files are generated together: logs carry the `traceId`/`spanId` of real spans, except for
logs of sampled-out traces and standalone logs (empty `traceId`).

Published sizes of the dataset (seed 42), logs and spans each:

| tier | logs | spans |
|---|---|---|
| XS | 10,006,642 | 9,975,987 |
| S | 100,116,080 | 99,969,540 |
| M | 1,001,747,257 | 999,936,151 |

All tiers cover the 7 days from `2026-01-01T00:00:00Z` to `2026-01-08T00:00:00Z`.

## Indices

| index | body | sort | inverted-indexed fields |
|---|---|---|---|
| `otel-logs` | `index-logs.json` | `@timestamp`, `service_name` asc | `body` (text, `ch_split_non_alpha` analyzer, no norms), `traceId`, `severity.text`, numeric and date fields |
| `otel-spans` | `index-spans.json` | `service_name`, `span_name`, `timestamp` asc | `trace_id`, numeric and date fields |

Both bodies are `dynamic: strict` for the record fields. Attribute maps (`resource.attributes.*`, `attributes.*`,
`resource_attributes.*`, `span_attributes.*`) use `disable_objects`, so each attribute key is one flat field; string
attributes added by the dynamic templates are `keyword` with `index: false`. Every other keyword is stored as a
column only (`index: false`). This is deliberate: on the Optimized engine an indexed filter field made the scan lose
time-range pruning, so `service.name` and `http.route` are not indexed. Span `events` are `nested`. Both index
caches are off by default.

The `*_attr_keys` and `*_attr_items` arrays are in the mappings but stay empty: they were filled by an ingest
pipeline that this workload does not use, and no query reads them.

## Queries

Every query is a `raw-request` `POST /_plugins/_ppl`. None uses relevance scoring: `match`, `match_phrase`, `like`
and `regex` act as filters, and results are counted or sorted by time.

| operation | level | index | window | what it asks |
|---|---|---|---|---|
| `q00-timestamps-in-window` | 1 | logs | 10h | 100 timestamps in a window |
| `q01-checkout-spans-count` | 1 | spans | 10m | Checkout spans in the last 10 minutes |
| `q02-tail-warn-logs-of-service` | 1 | logs | 15m | Tail: newest 100 WARN+ logs of one service, last 15 minutes |
| `q03-any-10-logs` | 1 | logs | 15m | Any 10 logs in the window |
| `q04-logs-of-one-trace` | 1 | logs | 24h | All logs of one trace |
| `q05-slowest-requests-of-endpoint` | 1 | spans | 24h | Slowest 100 requests of an endpoint, last 24 hours |
| `q06-newest-1000-logs` | 1 | logs | 7d | Newest 1,000 logs, all fields |
| `q07-errors-by-service` | 2 | logs | 1h | Errors by service, last hour |
| `q08-top-pods-by-errors` | 2 | logs | 7d | Top 20 pods by error log count over 7 days |
| `q09-biggest-traces` | 2 | spans | 7d | Biggest traces |
| `q10-log-rate-per-pod` | 3 | logs | 1h | Log rate per pod of one service, 5-minute buckets, last hour |
| `q11-error-timeline-of-service` | 3 | logs | 6h | Error timeline of one service, 1-minute buckets over 6 hours |
| `q12-log-volume-by-service` | 3 | logs | 7d | Log volume by service, 6-hour buckets over 7 days |
| `q13-apdex-per-service` | 4 | spans | 1h | Apdex per service, last hour |
| `q14-error-rate-by-version` | 4 | spans | 24h | Error rate by service.version for one service, last 24 hours |
| `q15-severity-class-per-service-day` | 4 | logs | 7d | Severity class per service per day over 7 days |
| `q16-daily-requests-mean-duration` | 4 | spans | 7d | Daily request count and mean duration by service over 7 days |
| `q17-total-and-error-log-count` | 4 | logs | 7d | Total and error log count over 7 days |
| `q18-distinct-pods` | 5 | logs | 15m | Distinct pods in the window |
| `q19-duration-percentiles` | 5 | spans | 1h | p50/p95/p99 duration by service and span name, last hour |
| `q20-distinct-traces-per-service` | 5 | spans | 1h | Distinct traces per service, last hour |
| `q21-red-per-service` | 5 | spans | 6h | RED per service (server spans), 15-minute buckets over 6 hours |
| `q22-distinct-error-pods-per-service` | 5 | logs | 24h | Distinct pods with errors per service, last 24 hours |
| `q23-daily-distinct-traces` | 5 | spans | 7d | Daily distinct traces over 7 days |
| `q24-hourly-p99-of-endpoint` | 5 | spans | 7d | Hourly p99 of one endpoint over 7 days |
| `q25-error-rate-per-namespace` | 6 | logs | 15m | Error rate per namespace (error test inside eval) |
| `q26-fulltext-term-count` | 6 | logs | 1h | Count of a full-text term, last hour |
| `q27-newest-logs-common-token` | 6 | logs | 10h | Newest 100 logs with a common token |
| `q28-newest-logs-phrase` | 6 | logs | 24h | Newest 100 logs matching a phrase, last 24 hours |
| `q29-fulltext-term-timeline` | 6 | logs | 24h | Full-text term in one service, 5-minute buckets over 24 hours |
| `q30-like-match-by-service` | 6 | logs | 24h | Wildcard (LIKE) match on body, count by service, last 24 hours |
| `q31-regex-count` | 6 | logs | 24h | Regular expression on body, count, last 24 hours |
| `q32-newest-logs-ilike` | 6 | logs | 7d | Newest 100 logs with an ILIKE substring |
| `q33-error-logs-first-word` | 7 | logs | 15m | ERROR logs with the first word extracted |
| `q34-error-logs-by-first-word` | 7 | logs | 15m | ERROR logs grouped by first word |
| `q35-access-status-per-minute` | 7 | logs | 15m | Access-log status per minute in us-east regions (rex parsing) |
| `q36-count-by-json-log-level` | 7 | logs | 15m | Count by LOG_LEVEL parsed from JSON bodies (spath) |
| `q37-log-patterns` | 7 | logs | 7d | Log patterns for a service |
| `q38-envoy-latency-parse` | 7 | logs | 7d | Envoy latency (parse) |
| `q39-one-error-log-per-pod` | 8 | logs | 15m | One ERROR log per pod, any 10 pods |
| `q40-busiest-pods` | 8 | logs | 15m | Busiest pods above 1,000 logs, one sample row each |
| `q41-slow-operations` | 8 | spans | 7d | Slow operations (eventstats) |
| `q42-service-dependency-join` | 9 | spans | 1h | Service dependency call counts (child to parent join), last hour |
| `q43-checkout-error-logs-join` | 9 | logs+spans | 1h-inc | Error logs inside checkout requests, by service, one hour |
| `q44-multi-term-count` | 6 | logs | 1h | Count of logs containing every one of several terms, in any order, last hour |

Levels: 1 filter and count or fetch, 2 group-by count, 3 time buckets, 4 several aggregations or eval, 5 percentile
or distinct count, 6 text search, 7 parsing (`rex`, `parse`, `spath`, `patterns`), 8 `dedup` or `eventstats`, 9 join.

### Time windows and literals

Every window ends at the dataset end, `2026-01-08 00:00:00` (UTC), and its length is in the table above. The
literals default to values of the seed-42 dataset, and can be overridden:

| parameter | default | used by |
|---|---|---|
| `service` | `frontend` | q10, q14, q29 |
| `err_service` | `frontend` | q02, q11 |
| `trace_id` | `77b60307f40dd7d5bc67e879c5285f8c` | q04 |
| `route` | `/api/cart` | q05, q24 |
| `term` | `xz5psyskx` (planted in 0.1% of logs) | q26, q29 |
| `phrase` | `vyrgz9qg2 t5kwpwygp` (0.1% of logs) | q28 |
| `phrase_t1`, `phrase_t2` | `vyrgz9qg2`, `t5kwpwygp` | q44 |
| `frag` | `tgqghwjt` | q30, q32 |
| `regex` | `jt2txjkhg` | q31 |

The source benchmark rotates windows and literals so that no query text repeats. This workload sends the same text
on every iteration, so with the index caches off it measures repeated execution of one text.

The text literals are planted identically at every tier. The trace id is not: the default is from tier M. For the
other tiers pass `trace_id:ea22f93ff1fd579a913725c614d2736c` (XS) or `trace_id:b45de5026ade2d6e2a320643c0d78f32` (S);
each has 5-50 logs and 5-200 spans in the last 24 hours.

## How to run

Full ingest and query:

```bash
opensearch-benchmark run \
  --workload-path=<repo>/otel_logs \
  --test-procedure=otel_logs \
  --target-hosts=<host>:9200 \
  --pipeline=benchmark-only
```

The procedure deletes and recreates both indices, bulk-loads both files, refreshes, force-merges (request timeout
600 s), refreshes again, waits for merges to finish, issues `POST /_flush?force=true` (Parquet segments commit on
flush), and runs the 45 queries.

Query only, against indices that are already loaded:

```bash
opensearch-benchmark run \
  --workload-path=<repo>/otel_logs \
  --test-procedure=otel_logs-query-only \
  --target-hosts=<host>:9200 \
  --pipeline=benchmark-only \
  --workload-params="logs_index_name:<logs index>,spans_index_name:<spans index>"
```

`--test-mode` needs `-1k` versions of the corpus files (`logs-1k.json.bz2`, `spans-1k.json.bz2`), which do not
exist yet.

## Parameters

| parameter | default | description |
|---|---|---|
| `logs_index_name` | `otel-logs` | Name of the logs index (created, loaded and queried). |
| `spans_index_name` | `otel-spans` | Name of the spans index. |
| `parquet_enabled_index` | `true` | Composite/Parquet index format and its per-field ZSTD settings. |
| `logs_shards` | 6 | Primary shards of the logs index. |
| `spans_shards` | 6 | Primary shards of the spans index. |
| `number_of_replicas` | 0 | Replicas per primary. |
| `index_caches_enabled` | `false` | `index.requests.cache.enable` and `index.queries.cache.enabled`. |
| `concurrent_max_slice_count` | unset | If set, a first task sets the persistent cluster setting `search.concurrent.max_slice_count` (the source benchmark used the data nodes' vCPU count, 16). |
| `bulk_size` | 5000 | Documents per bulk request. |
| `request_timeout` | 600 | Force-merge request timeout, in seconds. |
| `ingest_percentage` | 100 | Percentage of each corpus file to ingest. |
| `warmup_iterations` | 1 | Warmup iterations per query. |
| `test_iterations` | 3 | Measured iterations per query. |
| `search_clients` | 1 | Clients per query. |
| `target_throughput` | 1 | Target throughput per query, in operations per second. |

The ingest procedure also takes the `common_operations/workload_setup.json` parameters, such as
`bulk_indexing_clients` (default 8) and `cluster_health`. Per-query overrides follow the pattern
`<operation name with _>_<param>`, for example `q07_errors_by_service_iterations`,
`q07_errors_by_service_warmup_iterations`, `q07_errors_by_service_clients` and
`q07_errors_by_service_target_throughput`.

## Provenance

- Index bodies: the obench published layouts `ch-exact-np` (logs) and `improved-np` (spans). Shards, replicas,
  caches and the composite settings are made parameters; everything else is verbatim.
- Queries: the `ppl` texts of the obench W1 catalog, `Q0`-`Q44`, joined onto one line, with the windows and literals
  above filled in.
