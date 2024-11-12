# Compression

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/example.json)

```json
  "options": {
    "compression": "snappy",
}
```
The value for `compression` can be anything from: `UNCOMPRESSED`, `SNAPPY`, `GZIP`, `LZO`, `BROTLI`, `LZ4`, `ZSTD`.