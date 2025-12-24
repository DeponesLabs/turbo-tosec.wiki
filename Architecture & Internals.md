# Architecture & Internals

Turbo-TOSEC is designed as a high-throughput **ETL (Extract, Transform, Load)** pipeline specialized for hierarchical XML data. Unlike traditional DOM parsers that construct the entire document tree in memory, Turbo-TOSEC treats data as a stream, utilizing **Apache Arrow** and **DuckDB** to minimize serialization overhead.

## Data Schema

The core unit of data is a "ROM" entry. The database normalization is kept minimal to prioritize read performance (OLAP) over write mechanics (OLTP).

**Table:** `roms`

| Column Name | Type | Description |
| :--- | :--- | :--- |
| `dat_filename` | VARCHAR | Source filename (e.g., `Amiga - Games (TOSEC-v2023).dat`) |
| `platform` | VARCHAR | Extracted platform (e.g., `Commodore Amiga`) |
| `category` | VARCHAR | Sub-category (e.g., `Games`, `Applications`) |
| `game_name` | VARCHAR | The parent node name (Game/Machine title) |
| `title` | VARCHAR | Parsed title (stripped of metadata tags) |
| `release_year` | INTEGER | Parsed year (from brackets) |
| `description` | VARCHAR | Full description text |
| `rom_name` | VARCHAR | The specific file name inside the archive |
| `size` | BIGINT | File size in bytes |
| `crc` | VARCHAR | CRC32 Hash |
| `md5` | VARCHAR | MD5 Hash |
| `sha1` | VARCHAR | SHA-1 Hash |
| `status` | VARCHAR | Dump status (e.g., `good`, `baddump`) |
| `system` | VARCHAR | Parent directory name (System grouping) |

---

## Ingestion Pipelines

Turbo-TOSEC implements three distinct architectural strategies to handle data ingestion.

### 1. The Staged Pipeline (Map-Reduce / Batch)
*Flag:* `--staged`

Designed for **horizontal scalability** and **safety**. It decouples the XML parsing (CPU bound) from the Database insertion (I/O bound).

1.  **Orchestrator (`session.py`):** Scans files and spawns a pool of Worker Processes (`multiprocessing`).
2.  **Workers (`Map` Phase):** * Each worker picks a DAT file.
    * Streams XML using `ET.iterparse`.
    * Buffers data in Python `dict` structures.
    * **Transformation:** Converts the buffer to a **PyArrow Table** (schema-enforced).
    * **Staging:** Writes chunks to disk as **Parquet** files (Snappy compressed) in the temp directory.
    * *Advantage:* Python objects are destroyed immediately after writing, keeping RAM usage low and constant.
3.  **Loader (`Reduce` Phase):**
    * The Main Process waits for all workers to finish.
    * Initiates a **Bulk Load** using DuckDB's internal Parquet reader.
    * Query: `INSERT INTO roms SELECT * FROM read_parquet('temp/*.parquet')`.
    * *Advantage:* DuckDB reads Parquet files in parallel using its own optimized threads, bypassing Python completely.

### 2. The Direct Pipeline (Stream / Zero-Copy)
*Flag:* `--direct`

Designed for **vertical speed** and **latency**. It keeps data in RAM and pushes it to the DB as fast as possible.

1.  **Main Process:** Single-threaded execution loop (to avoid threading locks on the DB connection).
2.  **Stream:** Reads XML nodes incrementally.
3.  **Buffer:** Accumulates nodes into a batch (default: 50k rows).
4.  **Zero-Copy Handover:**
    * The batch is converted to an **Apache Arrow Table** in RAM.
    * DuckDB consumes the Arrow Table directly via its Python API.
    * *Why Arrow?* It facilitates zero-copy data sharing between the Python runtime and the DuckDB (C++) engine, eliminating the expensive serialization cost of `INSERT INTO ... VALUES (...)`.

### 3. Legacy Pipeline (In-Memory)
*Default Mode*

Traditional approach. Retained for validation and debugging.
* Loads the entire XML DOM tree into RAM.
* Parses to Python objects.
* Sends objects back to the Main Process via IPC (Pickle).
* Main Process executes standard SQL Inserts.
* *Bottleneck:* High memory usage and IPC serialization overhead.

---

## Component Overview

* **`cli.py`**: The entry point. Handles argument parsing, logging setup, and hardware capability detection (CPU count).
* **`session.py`**: The "Manager". Controls the lifecycle of the import, manages the process pool (`concurrent.futures`), and handles the staging directory cleanup.
* **`parser.py`**: The "Worker". Contains the logic to:
    * Detect file signatures (Magic Bytes: XML vs. CMP).
    * Parse XML (`xml.etree`) and Legacy CMP (Regex State Machine).
    * Write Parquet files using `pyarrow`.
* **`database.py`**: The Abstraction Layer.
    * Encapsulates all SQL logic.
    * Manages connection lifecycles (Context Manager).
    * Handles Schema creation and Migrations.
    * implements `export_to_parquet` and `import_from_parquet` logic.

## Technical Decisions

* **No Pandas:** The project explicitly avoids `pandas` to keep the binary size small and startup time instant. Data manipulation is handled via `pyarrow` (for typing/structures) and native Python lists.
* **DuckDB:** Chosen for its columnar storage engine which is ideal for analytical queries on ROM metadata (e.g., "Find all duplicate CRCs across 200k files").
* **Robust Parsing:** The parser includes fallback logic for malformed file sizes (e.g., handling "10mb", "0x10", "1024") and dirty string encodings common in older DAT files.