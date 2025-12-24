# Troubleshooting & FAQ

This page addresses common runtime issues, performance bottlenecks, and technical questions regarding `turbo-tosec`.

---

## 🛑 Common Errors

### 1. "System Resources Exhausted" / Process Killed (OOM)
**Symptom:** The process stops abruptly, or the OS kills the application.
**Cause:** You ran out of physical RAM. This usually happens in **Direct Mode** with massive datasets (e.g., loading 5GB+ XML into RAM) or if DuckDB's memory limit is too high for your system.

**Solutions:**
* **Switch to Staged Mode:** Use `--staged`. This offloads data to the disk (Parquet) and keeps RAM usage flat and predictable.
    ```bash
    turbo-tosec scan -i "./dats" --staged
    ```
* **Limit DB Memory:** Reduce the memory allocated to the DuckDB engine using `--db-memory`.
    ```bash
    turbo-tosec scan -i "./dats" --direct --db-memory "4GB"
    ```

### 2. "Disk Storage Full"
**Symptom:** `OSError: [Errno 28] No space left on device`.
**Cause:**
* **Staged Mode:** The temporary chunks generated in `--temp-dir` filled the drive.
* **DuckDB:** The resulting `.duckdb` file (which creates a WAL - Write Ahead Log during import) exceeded disk space.

**Solution:**
Point the `--temp-dir` or `--output` to a drive with more space.
```bash
turbo-tosec scan -i "./dats" --staged --temp-dir "D:/TempChunks" --output "D:/tosec.duckdb"

```

### 3. Low Performance on Mechanical HDDs

**Symptom:** High CPU usage but very slow progress, or loud disk noise.
**Cause:** **I/O Thrashing**. If you use high concurrency (`--workers 8`) on a spinning hard drive, the disk head spends more time seeking (jumping between files) than reading data.

**Solution:**
Force single-threaded or low-concurrency execution on HDDs.

```bash
# Recommended for HDD
turbo-tosec scan -i "./dats" --workers 1

```

### 4. "Version Mismatch" Warning

**Symptom:** `WARNING: Version Mismatch! (DB: TOSEC-v2023... vs Input: TOSEC-v2024...)`
**Cause:** You are trying to append new DATs to a database containing an older TOSEC version. Mixing versions corrupts the "integrity" of a collection.

**Solution:**

* **Wipe & Start Fresh (Recommended):** Use `--force-new` to upgrade.
* **Ignore (Not Recommended):** You can manually delete the `db_metadata` table via SQL if you really know what you are doing.

---

## ❓ Frequently Asked Questions (FAQ)

### Q: Why is `--direct` mode sometimes slower than `--staged`?

**A:** While `--direct` avoids disk I/O, it relies heavily on the OS memory allocator and Python's Garbage Collector. If your system starts **swapping** (using pagefile) because RAM is full, performance tanks. `--staged` mode is consistent because it relies on sequential disk writes, which are OS-friendly.

### Q: Why not use Pandas?

**A:** Pandas introduces a massive overhead (both in binary size and memory footprint). By using **Apache Arrow** (`pyarrow`) and native Python structures, `turbo-tosec` achieves "Zero-Copy" data transfer to DuckDB and keeps the executable size minimal (~50MB vs ~300MB).

### Q: How does the parser handle "10mb", "0x10", or messy sizes?

**A:** The parser (`parser.py`) includes a robust normalization routine. It handles:

* Hexadecimal values (e.g., `0x1000`, `$400`).
* Unit suffixes (KB, MB, GB).
* It defaults to `0` if the size is unparsable, ensuring the import doesn't crash due to a single bad XML attribute.

### Q: Can I delete the `temp_chunks` folder manually?

**A:** Yes. The program attempts to clean it up automatically upon completion. If the program crashes or is killed (SIGKILL), the folder might remain. You can safely delete it.

### Q: What is "Context Switching" overhead mentioned in the CLI?

**A:** If you set `--workers` higher than your physical CPU cores, the OS scheduler has to rapidly switch between threads. In CPU-bound tasks (like XML parsing), this switching cost outweighs the benefit of parallelism. Always keep `workers <= physical_cores`.

### Q: Does it support `zip` files containing DATs?

**A:** Currently, **No**. You must extract the `.dat` files first. The parser expects raw text streams (XML/CMP) to achieve maximum throughput. Reading from ZIPs would introduce a decompression bottleneck that violates our performance goals.