<p align="left">
    <img src="https://github.com/user-attachments/assets/1e97270f-7925-4cc2-8791-8d0cc77fe512" alt="No image!" width="100">
</p>

---

| Versions | [Releases](https://github.com/Altinity/parquet-regression/releases)            |
|----------|--------------------------------------------------------------------------------|
| License  | [Apache-2.0](https://github.com/Altinity/parquet-regression/blob/main/LICENSE) |

# 🧩 Parquetify

**Parquetify** is a lightweight tool leveraging the [parquet-java](https://github.com/apache/parquet-java) library to generate [Apache Parquet](https://parquet.apache.org/) files based on the file definition provided in a JSON file.

## 🌟 Features

| Feature                  | Description                                                                                                                                                                                                                                                                                                                                   |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Physical Data Types:** | All physical data types: `INT32`, `INT64`, `BOOLEAN`, `FLOAT`, `DOUBLE`, `BINARY`, `FIXED_LEN_BYTE_ARRAY`.                                                                                                                                                                                                                                    |
| **Logical Data Types:**  | Most logical types (except for `FLOAT16`): `UTF8`, `DECIMAL`, `DATE`, `TIME_MILLIS`, `TIME_MICROS`, `TIMESTAMP_MILLIS`, `TIMESTAMP_MICROS`, `ENUM`, `NONE`, `MAP`, `LIST`, `STRING`, `MAP_KEY_VALUE`, `TIME`, `INTEGER`, `JSON`, `BSON`, `UUID`, `INTERVAL`, `UINT_8`, `UINT_16`, `UINT_32`, `UINT_64`, `INT_8`, `INT_16`, `INT_32`, `INT_64`. |
| **Precision & Scale:**   | Precision and scale for `DECIMAL` types.                                                                                                                                                                                                                                                                                                      |
| **Compression:**         | `NONE`, `SNAPPY`, `GZIP`, `LZO`, `BROTLI`, `LZ4`, `ZSTD`.                                                                                                                                                                                                                                                                                     |
| **Encodings:**           | Automatically set by the writer for a given column.                                                                                                                                                                                                                                                                                           |
| **Bloom Filter:**        | Apply a bloom filter to specific columns or all columns (including those within groups).                                                                                                                                                                                                                                                      |
| **Writer Version:**      | Specify writer version (`1.0`, `2.0`).                                                                                                                                                                                                                                                                                                        |
| **Customizable Sizes:**  | Row group and page sizes.                                                                                                                                                                                                                                                                                                                     |

## 📚 Table of Contents

* [Parquet File Name](https://github.com/Altinity/parquet-regression/wiki/Specifying-the-Parquet-File-Name#parquet-file-name)
* [Options of the File](https://github.com/Altinity/parquet-regression/wiki/Specifying-Options-of-the-File)
* [File Compression](https://github.com/Altinity/parquet-regression/wiki/Choosing-File-Compression)
* [Writer Version](https://github.com/Altinity/parquet-regression/wiki/Choosing-the-Writer-Version)
* [Row and Page Size](https://github.com/Altinity/parquet-regression/wiki/Specifying-Row-And-Page-Size)
* [Bloom Filter](https://github.com/Altinity/parquet-regression/wiki/Enabling-the-Bloom-Filter)
* [Configure with Hadoop](https://github.com/Altinity/parquet-regression/wiki/Configure-With-Hadoop)
* [Integer Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Integer-Columns)
* [Unsigned Integer Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Unsigned-Integer-Columns)
* [UTF8 Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-UTF8-Columns)
* [Decimal Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Decimal-Columns)
* [Date Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Date-Columns)
* [Time and Timestamp Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Time-and-Timestamp-Columns)
* [JSON and BSON Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Json-and-Bson-Columns)
* [String Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-String-Columns)
* [Enum Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Enum-Columns)
* [UUID Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Uuid-Columns)
* [Float16 Column](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Float-16)
* [Array Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Array-Columns)
* [Nested Array Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Nested-Array-Columns)
* [Tuple Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Tuple-Columns)
* [Nested Tuple Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Nested-Tuple-Columns)
* [Schema Types](https://github.com/Altinity/parquet-regression/wiki/Schema-Types)
* [Encodings](https://github.com/Altinity/parquet-regression/wiki/How-Encodings-Work)
* [File Encryption](https://github.com/Altinity/parquet-regression/wiki/Creating-Encrypted-File)
* [Extra-Metadata-Entries.md](https://github.com/Altinity/parquet-regression/wiki/Extra-Metadata-Entries)
---