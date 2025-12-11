# Command Line Interface Reference

`turbo-tosec` works with subcommands. The general syntax is:

```bash
turbo-tosec <command> [options]
````

## 1\. Scan Mode (`scan`)

The default mode. Reads XML/CMP DAT files and imports them into DuckDB.

| Argument | Description | Example |
| :--- | :--- | :--- |
| `-i, --input` | **(Required)** Path to the root directory containing `.dat` files. | `-i "D:\DATs"` |
| `-o, --output` | Output database filename. Defaults to `tosec.duckdb`. | `-o "amiga.db"` |
| `-w, --workers` | Number of parallel threads. Use `1` for HDD, `4+` for SSD. | `-w 8` |
| `--resume` | Resume an interrupted import without asking. | `--resume` |
| `--force-new` | Delete existing DB and start fresh without asking. | `--force-new` |
| `--batch-size` | Number of rows per DB transaction. Default: 1000. | `-b 5000` |

-----

## 2\. Parquet Mode (`parquet`)

Converts DuckDB databases to/from Parquet files for use in other data tools (Excel, Pandas, Spark).

| Argument | Description | Example |
| :--- | :--- | :--- |
| `-d, --db` | The DuckDB database file to read from or write to. | `-d "tosec.duckdb"` |
| `-o, --export-file` | **Export:** Create a Parquet file from the DB. | `-o "backup.parquet"` |
| `-i, --import-file` | **Import:** Read a Parquet file into the DB. | `-i "data.parquet"` |

### Examples

**1. Exporting to Parquet**
*Exports the contents of `tosec.duckdb` to a compressed Parquet file.*
```bash
turbo-tosec parquet -d "tosec.duckdb" -o "tosec_backup.parquet"
````

**2. Importing from Parquet**
*Reads data from `tosec_backup.parquet` and appends it into `tosec.duckdb`.*

```bash
turbo-tosec parquet -d "tosec.duckdb" -i "tosec_backup.parquet"
```