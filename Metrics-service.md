Metrics service provides access to metrics and analytics for the services you're using. It's available at `metrics.datajet.io`.

## Endpoints 

### Basic metrics

Provides information about: 1) number of requests to Seer suggester (seer_suggest_req), 2) seer's ctr (seer_suggest_conv), 3) number of requests to Hawk search service (search_query_count), 4) number of search requests that converted.

`/1.0/metrics/<metric_name>/<interval_name>?key=<admin_key>&from=<from_unix_timestamp>&to=<to_unix_timestamp>`

where <metric_name> is one of the following:
* seer_suggest_req,
* seer_suggest_conv,
* search_query_count,
* search_query_conv_req

and interval type:
* int_1s
* int_1m
* int_5m
* int_1h

### Most searched queries with ctr
`/1.0/top-searches?key=<admin_key>`

Returns most searched queries (with ctr) for the last 24h.

### Unsuccessful queries
`/1.0/unsuccessful-searches?key=<admin_key>`

Returns most searched queries that did not return any results.