# 🍳 SQL Cookbook: Querying Your Collection

Once `turbo-tosec` has finished its job, you are left with a powerful `.duckdb` (or `.parquet`) file. This guide explains how to open it and provides useful SQL snippets to explore your retro gaming archive.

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
| `dat_filename` | VARCHAR | The source DAT file name (e.g., `Amiga - Games.dat`). |
| `platform` | VARCHAR | Extracted platform name (e.g., `Commodore Amiga`). |
| `game_name` | VARCHAR | The title of the game/software. |
| `description` | VARCHAR | Detailed description from the DAT. |
| `rom_name` | VARCHAR | The actual filename of the ROM inside a zip. |
| `size` | BIGINT | File size in bytes. |
| `crc`, `md5`, `sha1` | VARCHAR | Hash checksums for verification. |
| `status` | VARCHAR | Dump status (e.g., `good`, `baddump`). |
| `system` | VARCHAR | Parent folder name of the DAT file. |

---

## 🍲 Recipes (Example Queries)

You can run these SQL queries in DBeaver's "SQL Editor".

### 1. Basic Search (Case Insensitive)
Find all games containing "Mario" in their title.
```sql
SELECT game_name, rom_name, platform 
FROM roms 
WHERE game_name ILIKE '%Mario%'; 
-- ILIKE means "Insensitive LIKE" (ignores case)
````

### 2\. Verify a Specific ROM

You have a file on your disk and want to know if it's in the TOSEC set.
*(Replace the hash with your file's MD5)*

```sql
SELECT * FROM roms 
WHERE md5 = 'd41d8cd98f00b204e9800998ecf8427e';
```

### 3\. Count Games by Platform

Which system has the most ROMs in your collection?

```sql
SELECT platform, COUNT(*) as rom_count 
FROM roms 
GROUP BY platform 
ORDER BY rom_count DESC;
```

### 4\. Find "Bad Dumps"

List ROMs that are marked as bad or unverified.

```sql
SELECT game_name, rom_name, status 
FROM roms 
WHERE status != 'good';
```

### 5\. Find Duplicates (by Hash)

Find ROMs that appear in multiple DAT files (same content, different name/location).

```sql
SELECT md5, COUNT(*) as copies, STRING_AGG(dat_filename, ', ') as sources
FROM roms
GROUP BY md5
HAVING COUNT(*) > 1;
```

### 6\. Export a List to CSV

Want to share a list of your Commodore 64 games?

```sql
COPY (
    SELECT game_name, rom_name 
    FROM roms 
    WHERE platform = 'Commodore 64'
) TO 'c64_games.csv' (HEADER, DELIMITER ',');
```

-----

## 📦 Querying Parquet Files Directly

If you used the `parquet` command to export your data, you don't even need to import it back to query it\! You can query the file directly from the disk.

**Using DuckDB CLI or DBeaver:**

```sql
-- Read directly from the file without creating a table
SELECT * FROM read_parquet('path/to/your/backup.parquet') 
WHERE game_name ILIKE '%Zelda%' 
LIMIT 20;
```

```