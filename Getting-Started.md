# Getting Started: Your First Import

This guide assumes you have already downloaded the `turbo-tosec` executable (Windows/Linux) from the [Releases Page](https://github.com/deponeslabs/turbo-tosec/releases).

---

### Step 1: Acquire the Correct DAT Files

`turbo-tosec` needs data to process. It does not download the DATs for you.

**⚠️ CRITICAL:** The version of your DAT files must match the version of your ROM collection.
* **Why?** TOSEC updates frequently rename files and update hashes. If you have a ROM collection from **2012**, using **2025** DAT files will result in massive mismatches.

**Instructions:**

1.  Go to the official [TOSEC Website Downloads](https://www.tosecdev.org/downloads).
2.  Download the **Datfiles** zip file.
    * *Note:* Ensure the DAT version matches your ROM collection.
3.  **Important:** Extract the ZIP file into a folder.
    * *Tip:* Rename the extracted folder to something short (e.g., `DATs`) to make typing the path easier.
    * *Example Path:* `C:\RetroVault\DATs`

### Step 2: Open Terminal / Command Prompt

* **Windows:** Open `cmd` or `PowerShell` in the folder where you put `turbo-tosec.exe`.
* **Linux:** Open Terminal.

### Step 3: Choose Your Import Strategy

The `scan` command is used for importing data, but you can choose **how** it runs using flags.

#### 🚀 Option A: Staged Mode (Best for Reliability)
**Flag:** `--staged`

This strategy reads XML files and converts them into temporary **Parquet** chunks on disk before loading.
* ✅ **Low RAM:** Can process huge files on weak hardware.
* ✅ **Safe:** Uses checkpoints. If it crashes, it can resume.
* ✅ **Recommended:** For full TOSEC collections (massive data).

**Windows:**
```powershell
turbo-tosec.exe scan -i "C:\RetroVault\DATs" --staged -w 4

```

**Linux:**

```bash
./turbo-tosec scan -i "/home/user/DATs" --staged -w 4

```

---

#### ⚡ Option B: Direct Mode (Fastest)

**Flag:** `--direct`

This strategy streams XML data directly into the database engine (Arrow Buffer) without touching the disk for temporary files.

* ✅ **Fastest:** Zero-copy ingestion.
* ⚠️ **High RAM:** Requires more memory.
* ℹ️ **Best for:** Fast SSDs and smaller collections.

**Windows:**

```powershell
turbo-tosec.exe scan -i "C:\RetroVault\DATs" --direct -w 4

```

---

### Step 4: Wait & Finish

You will see a progress bar.

* **For Staged Mode:** You will see "Generating Parquet" followed by "Bulk Import".
* **For Direct/Standard:** You will see a single "Scanning" bar.

Once it reaches 100%, a database file will be created in the same folder.

* **Filename:** `tosec.duckdb`

🎉 **Congratulations!** You now have your TOSEC catalog in a structured SQL database.