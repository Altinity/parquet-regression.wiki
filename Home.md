# Generating Paruqet FIles From JSON With the Parquetify Tool

A simple tool that utilizes the [parquet-java](https://github.com/apache/parquet-java) library to generate Parquet files based on the structure provided from a JSON file.

# Features

**Generating Parquet files with:**

  * specific physical data types
  * specific logical data types
  * specific precision and scale for `DECIMAL`
  * compressions: `SNAPPY`, `ZSTD` or leaving the file `UNCOMPRESSED`
  * encodings: `DICTIONARY`, `BYTE_STREAM_SPLIT`, `PLAIN`
  * bloom filter on a specific column or on all columns including columns inside a group
  * specifying a writer version: `1.0`, `2.0`
  * specific row group size
  * specific page size

# Missing Functionality

**Generating Parquet files with:**

  * encodings: `DELTA_BYTE_ARRAY`, `DELTA_LENGTH_BYTE_ARRAY`, `RLE`, `BIT_PACKED`, `DELTA_BINARY_PACKED`
  * inserting data into `FLOAT16` columns
  * encryption on any level
  * compressionsL `GZIP`, `LZO`, `BROTLI`, `LZ4`