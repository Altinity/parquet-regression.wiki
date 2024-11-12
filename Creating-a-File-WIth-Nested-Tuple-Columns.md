# Nested Tuple

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/nested_tuple.json)


```json
    {
  "name": "attributes",
  "schemaType": "optionalGroup",
  "logicalType": "INT32",
  "fields": [
    {
      "name": "key_value",
      "schemaType": "requiredGroup",
      "fields": [
        {
          "name": "key",
          "schemaType": "required",
          "physicalType": "BINARY",
          "logicalType": "STRING"
        },
        {
          "name": "value",
          "schemaType": "optional",
          "physicalType": "BINARY",
          "logicalType": "STRING"
        }
      ]
    }
  ],
  "data": [{"key_value": [{"key": "tqwqmcqvqo", "value": "gkqcl"}]}]
}
```