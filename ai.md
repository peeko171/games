### Task: Convert a Multi-File Acorn BBC DFS Hex Dump into `disk.dsk` (Apple II DOS 3.3)

I am going to paste a **hexadecimal dump of an Acorn BBC Micro DFS disc image** (512-byte catalog in Sectors 0–1, followed by data sectors starting at `0x0200`) that can contain **1 to 31 files**.

Your job is to:
1. **Parse the Acorn BBC DFS Catalog (`0x0000`–`0x01FF`):**
   * **Number of files (`N`):** Read byte `0x0105` (catalog offset to last entry). Divide by 8 (`N = byte[0x0105] // 8`, up to 31 files).
   * **For each file `i` from `1` to `N`** (entry offset `entry = i * 8`):
     * **Filename & Directory (`Sector 0`, offset `entry` to `entry + 7`):**
       * Bytes `entry + 0` to `entry + 6`: 7-character ASCII filename (strip trailing spaces).
       * Byte `entry + 7` (bits 0–6): 1-character directory prefix (e.g., `$`). Bit 7 is the locked flag.
     * **Metadata (`Sector 1`, offset `0x0100 + entry` to `0x0100 + entry + 7`):**
       * Bytes `+0..+1`: Load address (16-bit little-endian).
       * Bytes `+2..+3`: Execution address (16-bit little-endian).
       * Bytes `+4..+5`: File length in bytes (16-bit little-endian, plus bits 4–5 of byte `+6` as bits 16–17).
       * Byte `+7`: Start sector number (plus bits 0–1 of byte `+6` as bits 8–9).
     * **Extract File Payload:** Read `length` bytes starting at byte offset `start_sector * 256` (e.g., sector `2` -> `0x0200`).
2. **Decode Each BBC BASIC File:**
   * Tokenized BBC BASIC lines start with `0x0D`, followed by a 2-byte **big-endian** line number, a 1-byte line length, tokenized BBC BASIC keywords (`0xF1` = `PRINT`, `0xE5` = `GOTO`, `0xE3` = `FOR`, `0xED` = `NEXT`, `0xE7` = `IF`, `0x8C` = `THEN`, `0xE8` = `INPUT`, `0xF4` = `REM`, etc.), and end with `0x0D`. The program terminates with `0xFF`.
   * *(If a file is plain ASCII text or binary data rather than tokenized BBC BASIC, preserve its data or convert line endings appropriately.)*
3. **Apply any requested edits** to the decoded program(s).
4. **Output a complete Python script** (cleanly formatted for **PythonAnywhere**, saving **`disk.dsk`** in the working directory) that builds a **143,360-byte Apple II DOS 3.3 `.dsk` image** containing **all** extracted files.

---

### Apple II DOS 3.3 Multi-File Target Specifications (`disk.dsk`)
Build a **143,360-byte (35 tracks × 16 sectors × 256 bytes)** DOS-order disk image where `offset = (track * 16 + sector) * 256`:

#### 1. Self-Booting Applesoft Shell (Track 0, Sector 0 — Offset `0x00000`)
Embed a 6502 bootloader on Track 0, Sector 0 (`byte = 0x01`) that copies the **first** tokenized Applesoft program (up to 208 bytes, stored at offset `0x30` in Sector 0) into `$0801`, sets `TXTTAB` (`$67-$68` = `$0801`) and `VARTAB`/`PRGEND` (`$69-$6A`, `$AF-$B0` = `$0801 + prog_len`), calls `JSR $FC58` (`HOME`), and executes `JMP $E003` (Applesoft `]` prompt).

#### 2. Applesoft BASIC Program Encoding (Per File)
For each decoded BASIC program:
1. Encode each line as: `[2-byte little-endian next-line pointer starting from 0x0801]` + `[2-byte little-endian line number]` + `[Applesoft tokenized body: e.g., PRINT=0xBA, GOTO=0xAB, FOR=0x81, NEXT=0x82, IF=0xAD, THEN=0xC4, INPUT=0x84, REM=0xB2; strings/literals in standard 7-bit ASCII]` + `[0x00 end-of-line]`.
2. End the program body with `00 00`.
3. For the DOS 3.3 file payload written to disk sectors, prepend a **2-byte little-endian** length of the tokenized program body (`len(prog_body)`).

#### 3. Sequential Track/Sector Allocation (Starting at Track 18 / `0x12`, Sector 1)
Allocate sectors sequentially across Track 18 (`0x12`), Track 19 (`0x13`), etc. (16 sectors per track, `0x00`–`0x0F`):
* For **each file**:
  * Allocate **1 sector** for its **Track/Sector List** (record `(ts_track, ts_sector)`).
  * Split the file's DOS payload (`2-byte length + prog_body`) into 256-byte chunks, allocating **`M` data sectors** sequentially.
  * Write each data sector pair `(data_track, data_sector)` into the Track/Sector List starting at byte offset `0x0C` (`0x0C, 0x0D`, `0x0E, 0x0F`, etc.).

#### 4. Catalog Sectors (Track 17 / `0x11`, Sectors 15 down to 1 — Offsets `0x11F00`–`0x11100`)
* Chain `0x01–0x02` from `11 0E` down to `00 00` on Sector 1.
* Each catalog sector holds up to **7 file entries** (35 bytes each, at offsets `0x0B`, `0x2E`, `0x51`, `0x74`, `0x97`, `0xBA`, `0xDD`). Spill over into Track 17, Sector 14 (`0x11E00`), etc., when there are more than 7 files.
* For **each 35-byte file entry**:
  * `+0x00`: `ts_track` (Track of file's T/S list)
  * `+0x01`: `ts_sector` (Sector of file's T/S list)
  * `+0x02`: `0x02` (File type: Applesoft BASIC)
  * `+0x03–0x20`: Extracted DFS filename converted to **high-bit ASCII** (`char | 0x80`), padded with `0xA0` to 30 bytes.
  * `+0x21–0x22`: Little-endian total sector count (`1 + M` data sectors).

#### 5. VTOC (Track 17 / `0x11`, Sector 0 — Offset `0x11000`)
* `0x01`: `0x11`, `0x02`: `0x0F`, `0x03`: `0x03`, `0x06`: `0xFE`, `0x27`: `0x7A`, `0x30`: last allocated track, `0x31`: `0x01`, `0x34`: `0x23`, `0x35`: `0x10`, `0x36–0x37`: `00 01`.
* Free-sector bitmaps (`0x38–0xC3`, 4 bytes per track for Tracks 0–34):
  * Mark Tracks 0, 1, 2, and 17 as full (`00 00 00 00`).
  * For every track `t` used by files (Track 18+), compute its 16-bit free-sector mask starting from `0xFFFF` and clearing bit `(15 - s)` for each allocated sector `s` (`0..15`), stored big-endian in bytes `0..1` followed by `00 00`.
  * Mark all remaining unused tracks free (`FF FF 00 00`).

---

### Input Acorn BBC DFS Hex Dump & Requested Updates

* **Acorn BBC DFS Hex Dump:**
  `[PASTE YOUR MULTI-FILE HEX DUMP HERE]`

* **Requested Changes to Any Program:**
  `[DESCRIBE CHANGES HERE, OR WRITE "KEEP ALL PROGRAMS AS-IS"]`
