## Regular Types

### Integers

#### Int8

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/int.json)

```json
  {
    "name": "int8",
    "schemaType": "required",
    "physicalType": "INT32",
    "logicalType": "INT8",
    "data": [1, 2, 3, 4, 5]
  }
```

#### Int16

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/int.json)

```json
  {
    "name": "int16",
    "schemaType": "required",
    "physicalType": "INT32",
    "logicalType": "INT16",
    "data": [1, 2, 3, 4, 5]
  }
```

#### Int32

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/int.json)

```json
  {
    "name": "int32",
    "schemaType": "required",
    "physicalType": "INT32",
    "logicalType": "INT32",
    "data": [1, 2, 3, 4, 5]
  }
```

#### Int64

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/int.json)

```json
  {
    "name": "int64",
    "schemaType": "required",
    "physicalType": "INT64",
    "logicalType": "INT64",
    "data": [1, 2, 3, 4, 5]
  }
```

#### UInt8

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/uint.json)

```json
  {
    "name": "uint8",
    "schemaType": "required",
    "physicalType": "INT32",
    "logicalType": "UINT8",
    "data": [1, 2, 3, 4, 5]
  }
```

#### UInt16

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/uint.json)

```json
  {
    "name": "uint16",
    "schemaType": "required",
    "physicalType": "INT32",
    "logicalType": "UINT16",
    "data": [1, 2, 3, 4, 5]
  }
```

#### UInt32

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/uint.json)

```json
  {
    "name": "uint32",
    "schemaType": "required",
    "physicalType": "INT32",
    "logicalType": "UINT32",
    "data": [1, 2, 3, 4, 5]
  }
```

#### Int64

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/uint.json)

```json
  {
    "name": "int64",
    "schemaType": "required",
    "physicalType": "INT64",
    "logicalType": "UINT64",
    "data": [1, 2, 3, 4, 5]
  }
```

- `name`: Column name.
- `schemaType`: Specifies whether the column allows null values (`required` means no null values).
- `physicalType`: Defines the physical data type.
- `logicalType`: Defines the logical type for better data interpretation.
- `data`: An array of values to populate the column.

## Complex Types

You can define nested types as follows:

```json
{
  "name": "person",
  "schemaType": "repeatedGroup",
  "fields": [
    {
      "name": "name",
      "schemaType": "optional",
      "physicalType": "BINARY",
      "logicalType": "STRING"
    },
    {
      "name": "age",
      "schemaType": "required",
      "physicalType": "INT32"
    }
  ],
  "data": [
    {
      "name": "Alice",
      "age": 30
    },
    {
      "name": "Bob",
      "age": 25
    }
  ]
}
```

- `repeatedGroup`: Defines an array of objects.
- `requiredGroup` and `optionalGroup`: Define tuple-like structures.

---