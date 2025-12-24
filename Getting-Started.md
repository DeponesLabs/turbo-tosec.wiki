# Welcome to the turbo-tosec wiki!

**turbo-tosec** is a high-performance command-line tool designed to parse, analyze, and convert massive TOSEC DAT collections into a queryable DuckDB database.

> 🚀 **New in v2.0:** Now features smart metadata extraction (Category, Clean Title, Release Year) and Parquet-based  **Staged Processing** for lightning-fast imports with low memory usage.

### 📚 Documentation

1.  [**Getting Started: From Zero to Database**](Getting-Started)  
    *A step-by-step tutorial: Downloading DATs, understanding **Streaming** vs **Staged** modes, and creating your first database.*
    
2.  [**CLI Reference & Commands**](CLI-Reference)  
    *Detailed explanation of every command (`scan`, `parquet`) and performance arguments (`--workers`, `--chunk-size`).*

3.  [**SQL Cookbook**](SQL-Cookbook)  
    *Useful SQL queries to extract data, filter by **Year** or **Category**, and analyze your collection.*