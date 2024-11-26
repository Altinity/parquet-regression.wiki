# Encodings



Encodings are set automatically by the writer for each column. Despite that the user can can choose to disable ro enable 
`DICITIONARY` encoding for the whole file by specifying the value for `dictionary_encoding` in the options.

[Full example here](https://github.com/Altinity/parquet-regression/blob/main/parquetify/src/schema-example/json/example.json)

```json
  "options": {
    "dictionary_encoding": "true",
}
```
The encodings change based on the `writerVersion`. Read more in the [Choosing the Writer Version](https://github.com/Altinity/parquet-regression/wiki/Choosing-the-Writer-Version)

