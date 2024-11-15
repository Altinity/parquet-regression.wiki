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

* [Home](https://github.com/Altinity/parquet-regression/wiki)
* [Specifying the Parquet File Name](https://github.com/Altinity/parquet-regression/wiki/Specifying-the-Parquet-File-Name#parquet-file-name)
* [Specifying Options of the File](https://github.com/Altinity/parquet-regression/wiki/Specifying-Options-of-the-File)
* [Choosing File Compression](https://github.com/Altinity/parquet-regression/wiki/Choosing-File-Compression)
* [Choosing the Writer Version](https://github.com/Altinity/parquet-regression/wiki/Choosing-the-Writer-Version)
* [Specifying Row and Page Size](https://github.com/Altinity/parquet-regression/wiki/Specifying-Row-And-Page-Size)
* [Enabling the Bloom Filter](https://github.com/Altinity/parquet-regression/wiki/Enabling-the-Bloom-Filter)
* [Configure with Hadoop](https://github.com/Altinity/parquet-regression/wiki/Configure-With-Hadoop)
* [Creating a File with Integer Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Integer-Columns)
* [Creating a File with Unsigned Integer Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Unsigned-Integer-Columns)
* [Creating a File with UTF8 Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-UTF8-Columns)
* [Creating a File with Decimal Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Decimal-Columns)
* [Creating a File with Date Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Date-Columns)
* [Creating a File with Time and Timestamp Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Time-and-Timestamp-Columns)
* [Creating a File with JSON and BSON Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Json-and-Bson-Columns)
* [Creating a File with String Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-String-Columns)
* [Creating a File with Enum Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Enum-Columns)
* [Creating a File with UUID Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Uuid-Columns)
* [Creating a File with Array Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Array-Columns)
* [Creating a File with Nested Array Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Nested-Array-Columns)
* [Creating a File with Tuple Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Tuple-Columns)
* [Creating a File with Nested Tuple Columns](https://github.com/Altinity/parquet-regression/wiki/Creating-a-File-With-Nested-Tuple-Columns)
* [Schema Types](https://github.com/Altinity/parquet-regression/wiki/Schema-Types)
---