# UTF8

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/utf8.json)

```json
  {
    "name": "utf8",
    "schemaType": "required",
    "physicalType": "BINARY",
    "logicalType": "UTF8",
    "data": ["one", "two", "three", "four", "five", "\uD83D\uDCE6"]
  }
```