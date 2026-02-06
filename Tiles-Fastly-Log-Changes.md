Some logging changes might be backwards-incompatible. This is how to transition with backwards incompatible changes

## Set up new fastly logging endpoint

1. Create a logging endpoint that has the same settings as the previous one
2. Adjust the path to increment the version number (e.g. /tile/**v18**/year=%Y/month=%m/day=%d/hour=%H/)
3. Make the necessary changes to the logging settings
4. Save

## Create a new Athena table
1. Create a new table
```sql
CREATE EXTERNAL TABLE fastly_raster_logs_v20 (
  `time` string, 
  `ip` string, 
  `request` string, 
  `host` string, 
  `referer` string, 
  `useragent` string, 
  `secchua` string,
  `fetchsite` string,
  `origin` string,
  `requestedwith` string,
  `accept` string, 
  `acceptlang` string, 
  `asn` bigint, 
  `country` string, 
  `datacenter` string, 
  `region` string, 
  `status` smallint, 
  `size` string, 
  `duration` int, 
  `cachehit` string, 
  `tls` string, 
  `render` string,
  `sigsci` string,
  `ja4` string,
  `ratelimit` string)
PARTITIONED BY ( 
  `year` int, 
  `month` int, 
  `day` int, 
  `hour` int)
ROW FORMAT SERDE 
  'org.apache.hadoop.hive.serde2.OpenCSVSerde' 
WITH SERDEPROPERTIES ( 
  'escapeChar'='\\', 
  'quoteChar'='\"', 
  'separatorChar'=',') 
STORED AS INPUTFORMAT 
  'org.apache.hadoop.mapred.TextInputFormat' 
OUTPUTFORMAT 
  'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
LOCATION
  's3://openstreetmap-fastly-raster-logs/tile/v20'
TBLPROPERTIES (
  'has_encrypted_data'='false', 
  'projection.day.digits'='2', 
  'projection.day.range'='1,31', 
  'projection.day.type'='integer', 
  'projection.enabled'='true', 
  'projection.hour.digits'='2', 
  'projection.hour.range'='0,23', 
  'projection.hour.type'='integer', 
  'projection.month.digits'='2', 
  'projection.month.range'='1,12', 
  'projection.month.type'='integer', 
  'projection.year.range'='2025,2040', 
  'projection.year.type'='integer')
```
Make a new aggregation table, if applicable
```sql
-- This uses the insert statement from tilelog to get all the types correct

CREATE TABLE logs.fastly_raster_success_logs_v3
WITH (
    external_location = 's3://openstreetmap-fastly-raster-processed-logs/success_logs/v3',
    partitioned_by = ARRAY['year', 'month', 'day', 'hour'],
    write_compression = 'ZSTD'
)
AS
SELECT
    time,
    ip,
    CAST(regexp_extract(request, '^GET /(\d{1,2})/(\d{1,6})/(\d{1,6})\.png', 1) AS integer) AS z,
    CAST(regexp_extract(request, '^GET /(\d{1,2})/(\d{1,6})/(\d{1,6})\.png', 2) AS integer) AS x,
    CAST(regexp_extract(request, '^GET /(\d{1,2})/(\d{1,6})/(\d{1,6})\.png', 3) AS integer) AS y,
    regexp_extract(request, ' HTTP/(.+?)$', 1) AS version,
    host,
    referer,
    useragent,
    secchua,
    fetchsite,
    origin,
    requestedwith,
    accept,
    acceptlang,
    asn,
    country,
    datacenter,
    region,
    status,
    CAST(NULLIF(size,'"-"') AS integer) AS size,
    duration,
    cachehit,
    tls,
    render,
    year,
    month,
    day,
    hour
FROM logs.fastly_raster_logs_v19
WITH NO DATA;
```

```sql
CREATE TABLE logs.fastly_raster_minimised_logs_v3
WITH (
    external_location = 's3://openstreetmap-raster-tile-aggregated-logs/fastly_minimised_logs/v3',
    partitioned_by = ARRAY['year', 'month', 'day', 'hour']
)
AS
SELECT
    COUNT(*) AS requests,
    COUNT(DISTINCT ip) AS distinct_ip,
    SUM(size) AS size,
    SUM(duration) AS duration,
    z,
    version,
    referer,
    useragent,
    secchua,
    fetchsite,
    origin,
    requestedwith,
    accept,
    acceptlang,
    asn,
    country,
    datacenter,
    region,
    status,
    cachehit,
    tls,
    render,
    year,
    month,
    day,
    hour
FROM logs.fastly_raster_success_logs_v3
GROUP BY
    z,
    version,
    referer,
    useragent,
    secchua,
    fetchsite,
    origin,
    requestedwith,
    accept,
    acceptlang,
    asn,
    country,
    datacenter,
    region,
    status,
    cachehit,
    tls,
    render,
    year,
    month,
    day,
    hour
WITH NO DATA;
```

```sql
CREATE TABLE logs.fastly_raster_location_logs_v3
WITH (
    external_location = 's3://openstreetmap-raster-tile-aggregated-logs/fastly_location_logs/v3',
    partitioned_by = ARRAY['year', 'month', 'day', 'hour']
)
AS
SELECT
    COUNT(*) AS requests,
    COUNT(DISTINCT ip) AS distinct_ip,
    SUM(size) AS size,
    SUM(duration) AS duration,
    z,
    x,
    y,
    country,
    year,
    month,
    day,
    hour
FROM logs.fastly_raster_success_logs_v3
GROUP BY
    z,
    x,
    y,
    country,
    year,
    month,
    day,
    hour
WITH NO DATA;
```

2. Verify it works with and any changes are appropriate
3. Wait at least one day so there is current data for a full day in the new tables

## Adjust log analysis queries
Insert stuff here about updating tilelog