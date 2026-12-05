---
title: "Bulk Find and Replace in Linux"
description: "Use sed, grep and find to bulk find and replace text across many files on Linux: quick in-place replace, recursive and per-extension recipes, custom delimiters for special characters, and three safety rules before you overwrite anything."
date: 2026-12-05
category: linux
tags: [linux, sed, cli, bash, find]
draft: false
lang: en
---

When working with source code or managing servers, updating a recurring string across dozens or hundreds of files is a common task. Instead of manually opening and editing each file, you can leverage the Linux command line to get it done in seconds.

Here are the fastest and safest ways to bulk find and replace text using `sed`.

---

## 1. Quick Replace in the Current Directory

If all target files are located in the same folder, a basic `sed` command is the fastest approach:

```bash
sed -i 's/old_keyword/new_keyword/g' *
```

**Parameter breakdown:**

* `-i` (in-place): Overwrites the original files directly with the changes.
* `s`: The substitute command.
* `g` (global): Replaces all occurrences on each line (without `g`, `sed` only replaces the first match per line).

---

## 2. Advanced Use Cases

### Recursive Replace Across Subdirectories

For optimal performance when scanning thousands of nested files, combine `grep` and `xargs`. This filters out only the files containing the keyword before invoking `sed`, while safely handling filenames with spaces:

```bash
grep -rlZ "old_keyword" . | xargs -0 sed -i 's/old_keyword/new_keyword/g'
```

### Target Specific File Extensions

If you only want to modify a specific file type (such as `.txt` or `.conf`), use `find`:

```bash
find . -type f -name "*.txt" -exec sed -i 's/old_keyword/new_keyword/g' {} +
```

### Strings with Special Characters (URLs, Paths)

When your search string contains forward slashes (`/`), using `/` as the default delimiter in `sed` will cause syntax errors. Simply switch the delimiter to `|` or `#`:

```bash
sed -i 's|https://old-domain.com|https://new-domain.com|g' *
```

---

## 3. Safety Rules Before Hitting Enter

Bulk overwriting carries the risk of corrupting files if you make a typo. Always keep these 3 safety tips in mind:

1. **Do a Dry-run:** Omit the `-i` flag to preview the changes directly in your Terminal without modifying the actual file:

   ```bash
   sed 's/old_keyword/new_keyword/g' sample_file.txt
   ```

2. **Create Automatic Backups:** Append a file extension directly to the `-i` flag (e.g., `-i.bak`). `sed` will automatically save a backup copy before overwriting:

   ```bash
   sed -i.bak 's/old_keyword/new_keyword/g' *
   ```

3. **Note for macOS Users:** macOS uses BSD `sed` instead of GNU `sed`. As a result, you must provide an empty pair of single quotes right after the `-i` flag:

   ```bash
   sed -i '' 's/old_keyword/new_keyword/g' *
   ```
