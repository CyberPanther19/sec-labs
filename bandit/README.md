# OverTheWire: Bandit Notes

### Levels 0–9
Covered basic navigation, hidden files, spaces/dashes in filenames, file inspection, and text filtering (`ls`, `cd`, `cat`, `file`, `find`, `grep`, `sort`, `uniq`, `strings`).

### Level 10
- **What broke:** Data was base64 encoded.
- **What fixed it:** Decoded with `base64 -d`.
- **Command learned:** `base64 -d data.txt`

### Level 11
- **What broke:** Text was ROT13 shifted.
- **What fixed it:** Translated letters back by 13 positions using `tr`.
- **Command learned:** `cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'`

### Level 12
- **What broke:** Hexdump layered with nested compression (`gzip`, `bzip2`, `tar`).
- **What fixed it:** Reversed the hexdump with `xxd -r`, then repeatedly inspected the output with `file` to identify each compression layer until reaching ASCII text.
- **Workaround:** Renamed files to `.gz` or `.bz2` when required by `gzip -d` / `bunzip2` before extracting.
- **Commands learned:** `xxd -r data.txt > binary`, `file`, `gzip -d`, `bunzip2`, `tar -xvf`
