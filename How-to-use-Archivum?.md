## What is Archivum?

Archivum is a deterministic backup and restore tool written in Rust. It scans directories, builds a human‑readable index, and stores data in standard TAR archives that can be restored exactly to their original structure.

Archivum is designed to work seamlessly with **Ciph** for encryption, while still remaining usable with normal file managers.

---

## Installation

### Build from source

```bash
cargo build --release
```

The binary will be available at:

```bash
./target/release/archivum
```

---

## Make `archivum` available globally (recommended)

### Option 1: Temporary (current shell only)

```bash
export PATH=$PATH:$(pwd)/target/release
```

### Option 2: Permanent (recommended)

Add this line to `~/.bashrc`, `~/.zshrc`, or `~/.profile`:

```bash
export PATH="$PATH:/full/path/to/archivum/target/release"
```

Then restart the terminal.

Now you can use:

```bash
archivum
```

from anywhere.

---

## Basic Usage

### Create an archive

```bash
archivum create <source_dir> <output_dir> [max_gb]
```

Example:

```bash
archivum create testdata backup 1
```

This will create:

* `backup/index.arc.json` (human‑readable index)
* `backup/data.part000.tar`, `data.part001.tar`, …

---

### List archive information

```bash
archivum list backup/index.arc.json
```

Shows file count, directory count, and total size.

---

### Restore archive

```bash
archivum restore backup/index.arc.json restored
```

Restores files and directory structure into `restored/`.

---

## Archive Format

Archivum intentionally keeps things simple:

* **Index**: JSON (`index.arc.json`) – readable, searchable, debuggable
* **Data**: Standard TAR files – usable in any file manager

This means:

* You can extract TAR files manually if needed
* Archivum provides **accurate restore paths** using the index

---

## Encryption with Ciph

Archivum is designed to pair with **Ciph** for encryption.

Typical workflow:

```bash
archivum create data backup
ciph encrypt backup backup.ciph meta_pass data_pass 16
```

GitHub (Ciph):
[https://github.com/ankit-chaubey/ciph](https://github.com/ankit-chaubey/ciph)

---

## Current Limitations

* Original timestamps (mtime/atime) are **not yet restored**
* `.arc` single‑file container format not implemented yet
* Restore currently uses current timestamp

These are planned for future releases.

---