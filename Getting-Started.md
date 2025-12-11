# Getting Started: Your First Import

This guide assumes you have already downloaded the `turbo-tosec` executable (Windows/Linux) from the [Releases Page](https://github.com/berkacunas/turbo-tosec/releases).

---

### Step 1: Download TOSEC DATs

`turbo-tosec` needs data to process. It does not download the DATs for you.

1.  Go to the official [TOSEC Website Downloads](https://www.tosecdev.org/downloads).
2.  Download the latest **Datfiles** zip file.
3.  **Important:** Extract the ZIP file into a folder.
    * *Tip:* The extracted folder name is usually very long (e.g., `TOSEC - DAT Pack - Complete (4743)...`). We recommend **renaming** it to something shorter like `TOSEC-v2025-03-13`.
    * *Example Path:* `C:\RetroVault\TOSEC-v2025-03-13`

### Step 2: Open Terminal / Command Prompt

* **Windows:** Open `cmd` or `PowerShell` in the folder where you put `turbo-tosec.exe`.
* **Linux:** Open Terminal.

### Step 3: Run the Scan

Use the `scan` command to ingest the DAT files.

**For Windows:**
```powershell
turbo-tosec.exe scan -i "C:\RetroVault\TOSEC-v2025-03-13" -w 4
````

**For Linux:**

```bash
./turbo-tosec scan -i "/home/user/TOSEC-v2025-03-13" -w 4
```

  * **`-i`**: The folder you extracted in Step 1.
  * **`-w 4`**: Uses 4 CPU cores (Turbo Mode). If you have a slow HDD, remove this part.

### Step 4: Wait & Finish

You will see a progress bar. Once it reaches 100%, a database file will be created in the same folder.

* **Default Name:** `tosec.duckdb`
* **Custom Name:** If you used the `--output` (or `-o`) flag, the file will be named accordingly.

🎉 **Congratulations!** You now have the entire TOSEC catalog in a single SQL database.