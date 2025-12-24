# 🍳 SQL Cookbook: Querying Your Collection

Once `turbo-tosec` has finished its job, you are left with a powerful `.duckdb` database. This guide explains how to open it and provides useful SQL recipes to explore your retro gaming archive.

---

## 🛠️ Step 1: Opening the Database

We recommend **DBeaver Community Edition** (Free & Open Source) to browse your data. It has native support for DuckDB.

### How to Connect (DBeaver)
1.  **Download & Install:** Get [DBeaver Community](https://dbeaver.io/download/).
2.  **Create Connection:** Click the "New Database Connection" icon (plug with a plus sign).
3.  **Select DuckDB:** Type "DuckDB" in the search box and select it.
4.  **Open File:** In the "Path" field, browse and select your `tosec.duckdb` file.
    * *Note: If it asks to download drivers, click Yes/Download.*
5.  **Finish:** Click Finish. You can now expand the tables on the left sidebar.

---

## 📖 The Schema

All your data resides in the main table called **`roms`**.

| Column | Type | Description |
| :--- | :--- | :--- |
| `dat_filename` | VARCHAR | Source DAT file name (e.g., `Amiga - Games.dat`). |
| `platform` | VARCHAR | Extracted platform name (e.g., `Commodore Amiga`). |
| `category` | VARCHAR | Sub-category (e.g., `Games`, `Applications`, `Educational`). |
| `game_name` | VARCHAR | The full raw name from the DAT XML. |
| `title` | VARCHAR | **Cleaned title** (No brackets, no metadata). |
| `release_year` | INTEGER | **Parsed Year** (e.g., `1993`). |
| `description` | VARCHAR | Detailed description from the DAT. |
| `rom_name` | VARCHAR | The actual filename of the ROM inside the archive. |
| `size` | BIGINT | File size in **bytes**. |
| `crc`, `md5`, `sha1` | VARCHAR | Hash checksums for verification. |
| `status` | VARCHAR | Dump status (e.g., `good`, `baddump`). |
| `system` | VARCHAR | Parent folder name (System grouping). |

---

## 🍲 Recipes (Example Queries)

Run these queries in your SQL Editor to extract insights.

### 1. Basic Search (Case Insensitive)
Find all games containing "Mario" in their cleaned title.
```sql
SELECT title, release_year, platform 
FROM roms 
WHERE title ILIKE '%Mario%'
ORDER BY release_year;
-- ILIKE is specific to DuckDB/PostgreSQL (Case Insensitive)

```

### 2. Storage Analysis (Size by Platform)

Which system takes up the most space? (Converts Bytes to GB).

```sql
SELECT 
    platform, 
    COUNT(*) as rom_count,
    ROUND(SUM(size) / 1024 / 1024 / 1024, 2) as size_gb
FROM roms 
GROUP BY platform 
ORDER BY size_gb DESC;

```

### 3. The "Golden Era" Query

Find all games released between 1990 and 1995 for a specific platform.

```sql
SELECT title, release_year 
FROM roms 
WHERE platform = 'Commodore Amiga' 
  AND release_year BETWEEN 1990 AND 1995
ORDER BY release_year DESC;

```

### 4. Verify a Specific File (MD5)

You have a file on your disk and want to identify it.
*(Replace the hash with your file's MD5)*

```sql
SELECT * FROM roms 
WHERE md5 = 'd41d8cd98f00b204e9800998ecf8427e';

```

### 5. Find "Bad Dumps"

List ROMs marked as corrupt or unverified in the DATs.

```sql
SELECT game_name, status, dat_filename
FROM roms 
WHERE status != 'good';

```

### 6. Find Duplicates (Cross-DAT)

Find the same ROM (identical hash) appearing in different collections.

```sql
SELECT md5, COUNT(*) as copies, LIST(dat_filename) as found_in
FROM roms
GROUP BY md5
HAVING COUNT(*) > 1
ORDER BY copies DESC
LIMIT 50;

```

### 7. Export a List to CSV

Export your filtered list to a file.

```sql
COPY (
    SELECT title, release_year, rom_name 
    FROM roms 
    WHERE platform = 'Sony PlayStation'
) TO 'ps1_games.csv' (HEADER, DELIMITER ',');

```

---

## 📦 Querying Parquet Files Directly

If you used the `parquet` command or have a folder of staged parquet files, you don't even need to import them back! DuckDB can query the file system directly.

**Query a single file:**

```sql
SELECT * FROM read_parquet('backup.parquet') LIMIT 10;

```

**Query an entire folder (Glob Pattern):**
This is extremely fast and acts like a virtual database.

```sql
SELECT COUNT(*) FROM read_parquet('temp_chunks/*.parquet');

```
