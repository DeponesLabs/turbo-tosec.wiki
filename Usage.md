# Usage Guide

**Turbo-TOSEC** is distributed as a standalone binary. There is **no installation required**.
Simply download the executable for your OS, place it in your path (optional), and run it from the terminal.

## Basic Syntax

```bash
turbo-tosec <command> [arguments]

```

### Commands

* `scan`: (Default) Scans a directory for DAT files and ingests them into the database.
* `parquet`: Utilities to export the database to Parquet or import from a Parquet file.

---

## 1. The scan Command

The core function of the application. It traverses the input directory, detects TOSEC versions, and ingests data.

### Basic Usage (Default)

By default, **Turbo-TOSEC** uses the **Staged (ETL)** strategy. This is the safest method for large datasets as it prevents memory overflows by using temporary files.

To scan a folder using the default settings:

```bash
turbo-tosec scan --input "C:\Retro\TOSEC_DATs"

```

---

### Ingestion Strategies (Critical)

You can override the default behavior to optimize for your specific hardware or dataset size using the flags below.

#### A. Direct Mode (`--direct`)

**Best for:** High-performance SSDs, sufficient RAM, and pure speed.
**Flag:** `--direct`

Streams XML data directly into Apache Arrow buffers in memory, then performs a "Zero-Copy" insert into DuckDB. Minimal disk I/O but requires more RAM.

```bash
turbo-tosec scan -i "./dats" --direct

```

#### B. Staged Mode (Default)

**Best for:** Massive datasets (All TOSEC), systems with limited RAM, or HDDs.
**Flag:** `(None needed)` or explicit `--staged`

Worker processes parse XML and write temporary Parquet files to disk (`--temp-dir`). Once parsing is complete, the main process performs a bulk load into DuckDB. This prevents OOM (Out of Memory) errors.

```bash
# Explicit command (same as default):
turbo-tosec scan -i "./dats" --staged --workers 4

```

#### C. Legacy Mode (`--legacy`)

**Best for:** Small datasets or debugging.
**Flag:** `--legacy`

Uses the standard DOM parsing method (In-Memory). This was the default behavior in v1.0 but is now optional. It loads entire XML trees into RAM before processing.

```bash
turbo-tosec scan -i "./dats" --legacy

```

---

## 2. Performance Tuning

Turbo-TOSEC allows granular control over system resources.

### Concurrency (`--workers`)

Controls how many parallel processes are spawned to parse files.

* **Default:** `1`
* **Auto-Detect:** Set to `0` to use all available CPU cores.

> **⚠️ Hardware Note:**
> * **SSD Users:** You can safely increase workers (e.g., `4-16`) to saturate the CPU.
> * **HDD (Mechanical) Users:** Keep workers low (`1-4`). High concurrency on HDDs causes excessive disk seeking (thrashing), which *reduces* performance.
> 
> 

### Database Memory (`--db-memory`)

DuckDB is aggressive with memory. You can cap its usage.

* **Format:** Percentage (`75%`) or absolute (`8GB`, `16GB`).
* **Default:** `75%` of total system RAM.

```bash
# Limit DB to 4GB RAM to leave room for other apps
turbo-tosec scan -i "./dats" --direct --db-memory "4GB"

```

### Database Threads (`--db-threads`)

Controls how many threads DuckDB uses for background tasks (sorting, indexing) *per worker*.

* **Default:** `1` (Recommended for bulk inserts to avoid context switching overhead).

---

## 3. Database Management

### Resuming an Import (`--resume`)

If an import was interrupted, use this flag. The system checks the `processed_files` table and skips DATs that are already committed.

```bash
turbo-tosec scan -i "./dats" --staged --resume

```

### Force Fresh Start (`--force-new`)

Wipes the existing database tables (`roms`, `processed_files`, `metadata`) before starting.

```bash
turbo-tosec scan -i "./dats" --force-new

```

---

## 4. The `parquet` Command

Use this for backing up your data or moving it to another analytical tool (Excel, PowerBI, Pandas) without re-scanning XMLs.

**Export to Parquet:**

```bash
turbo-tosec parquet --db "tosec.duckdb" --export-file "tosec_backup.parquet"

```

**Import from Parquet:**

```bash
turbo-tosec parquet --db "new_tosec.duckdb" --import-file "tosec_backup.parquet"

```

---

## Argument Reference

| Argument | Short | Description | Default |
| --- | --- | --- | --- |
| `--input` | `-i` | Input directory path containing `.dat` files. | **Required** |
| `--output` | `-o` | Output DuckDB filename. | `tosec.duckdb` |
| `--workers` | `-w` | Number of worker processes (0 = Auto). | `1` |
| `--staged` |  | Use Staged (Stream -> Parquet -> DB) strategy. | `True` |
| `--direct` |  | Use Direct (Stream -> Arrow) strategy. | `False` |
| `--legacy` |  | Use Legacy (DOM -> Memory) strategy. | `False` |
| `--batch-size` | `-b` | Rows per transaction commit (Legacy/Direct only). | `1000` |
| `--temp-dir` |  | Directory for temp chunks (Staged mode). | `temp_chunks` |
| `--db-memory` |  | Max RAM for DuckDB (e.g., '8GB', '75%'). | `75%` |
| `--no-open-log` |  | Do NOT open the log file automatically on error. | `False` |

---