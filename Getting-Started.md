# Getting Started: Your First Import

This guide assumes you have already downloaded the `turbo-tosec` executable (Windows/Linux) from the [Releases Page](https://github.com/deponeslabs/turbo-tosec/releases).

---

### Step 1: Acquire the Correct DAT Files

`turbo-tosec` is a processing engine; it needs data to work. It does **not** download the DAT files for you.

> **⚠️ CRITICAL: MATCH YOUR VERSIONS**
>
> The version of your DAT files **must match** the version of your ROM collection.
>
> * **Why?** TOSEC updates frequently involve renaming files and updating hash information.
> * **The Risk:** If you have a legacy ROM collection from **2012** but try to scan it with **2025** DAT files, `turbo-tosec` will report thousands of "Missing Files" or "Bad Dumps" simply because the filenames changed over the years.

#### Instructions:

1.  Go to the official [TOSEC Website Downloads](https://www.tosecdev.org/downloads).
2.  Download the **Datfiles** zip package.
    * *Note:* Verify that the DAT pack version matches your collection's era.
3.  **Important:** Extract the ZIP file into a folder. Do not scan the zip file directly.
    * *Tip:* Rename the extracted folder to something short (e.g., `DATs`) to make typing the path easier in the CLI.

#### Expected Folder Structure

After extracting, your folder should look something like this. This is the path you will feed to `turbo-tosec`:

```text
C:\RetroVault\DATs\  <-- POINT THE TOOL HERE (Scans everything)
│
├── TOSEC-v2023-09-02-CM\ <-- OR HERE (Scans only this version)
│   ├── Commodore Amiga - Games\
│   │   ├── Commodore Amiga - Games - [ADF] (TOSEC-v2023-09-02).dat
│   │   ├── Commodore Amiga - Games - [IPF] (TOSEC-v2023-09-02).dat
│   │   └── ...
│   ├── IBM PC Compatibles\
│   └── ...

```

---

### Step 2: Running the Scan

Now that your DATs are ready, you can run your first scan.

```bash
# Basic usage
turbo-tosec scan -i "C:\RetroVault\DATs"

```

For more advanced options, see the [[Usage Guide]].
