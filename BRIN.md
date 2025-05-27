# 📦 BRIN Index (Block Range Index) – Legacy Module

This module provides a working implementation of a **Block Range Index (BRIN)**, a compact and efficient indexing technique designed for large, physically ordered datasets. Although not connected to the main engine in the current version, it is fully implemented and can be enabled or reused for specific scenarios or benchmarking purposes.

---

## ⚙️ General Description

The BRIN index stores summarized metadata about physical blocks of records. Each **block summary** keeps:

- A position range (`start_pos`, `end_pos`)
- The minimum and maximum value within the block
- A record count

Search and range queries are resolved by scanning only the relevant blocks that potentially contain the values, making it ideal for data that is **naturally ordered** (e.g., timestamps, IDs).

---

## 🧩 Components

- `BlockSummary`: encapsulates the metadata of a record range (min, max, count, positions)
- `BRINFile`: manages binary storage of block summaries (`.brin` file), using fixed-length `struct` formats
- `BRINIndex`: manages the index logic, including insertions, block splitting, merging, range and exact queries

---

## 🔍 `search(key)`

Returns the list of physical positions where the record has value `key`.

### How it works:
1. Locate the block that may contain the key via binary search.
2. Iterate over the block's range and filter by value.

```python
def search(self, key):
    ...
    for p in range(blk.start_pos, blk.end_pos + 1):
        rec = rf.read(p)
        if rec and rec.values[ci] == key:
            res.append(p)
```

## 🔎 rangeSearch(low, high):
Performs a range query and returns all positions such that `low <= value <= high`.

Strategy:
1. Scan only the blocks whose [`min, max`] overlap with the query range.

2. Check each record in the selected blocks to verify it lies in range.

```python
for blk in self.blocks:
    if blk.max_value < low:
        continue
    if blk.min_value > high:
        break
    ...
```


## ➕ insert(position, value)
Inserts a new record value into the index. If the corresponding block exceeds its size limit, it is split into two.

Behavior:
* If the value falls into an existing block: update the summary and try to split if needed.

* Otherwise, a new block is created for the value.
```python
def insert(self, position, value):
    ...
    if bi is not None:
        blk.min_value = min(blk.min_value, value)
        blk.max_value = max(blk.max_value, value)
        ...
        self._split_block(bi)
    else:
        # Create new block
```

## ❌ delete(key)

Deletes all records where `value == key` and adjusts the block.

* If the resulting block is empty, it is removed.

* If reduced, the block is rebuilt and a merge is attempted with adjacent blocks.

```python
def delete(self, key):
    rf = RecordFile(self.schema)
    ci = self._col_idx()
    bi = self._find_block(key)
    if bi is None:
        return False
    blk = self.blocks[bi]
    vals = []
    deleted = False
    for p in range(blk.start_pos, blk.end_pos+1):
        rec = rf.read(p)
        if rec and rec.values[ci] == key:
            rf.delete(p)
            deleted = True
        elif rec and rec.values[ci] is not None:
            vals.append((p, rec.values[ci]))
    if not deleted:
        return False
    if vals:
        ps, vs = zip(*vals)
        self.blocks[bi] = BlockSummary(min(ps), max(ps), min(vs), max(vs), len(ps))
    else:
        del self.blocks[bi]
    self._merge_blocks()
    self._save()
    return True
```

## ✏️ update(key, new_record)
Searches for a record with `value == key`, deletes it, and inserts the updated record at a new position.
```python
def update(self, key, new_record):
    rf = RecordFile(self.schema)
    ci = self._col_idx()
    pos = 0
    found = False
    while True:
        try:
            rec = rf.read(pos)
        except Exception:
            break
        if rec and rec.values[ci] == key:
            rf.delete(pos)
            new_pos = rf.append(new_record)
            new_key = new_record.values[ci]
            self.insert(new_pos, new_key)
            found = True
            break
        pos += 1
    return found
```
🔁 This operation is linear over the file and stops at the first match.

## 📋 getAll()
Returns all valid record positions indexed by the BRIN structure.
```python
def getAll(self):
    rf = RecordFile(self.schema)
    ci = self._col_idx()
    res = []
    pos = 0
    while True:
        try:
            rec = rf.read(pos)
        except Exception:
            break
        if rec and rec.values[ci] is not None:
            res.append(pos)
        pos += 1
    return res
```
🧠 It scans the full data file to collect all non-deleted records based on the indexed column.

## ⚠️ Limitations and Performance Notes
 
* BRIN is optimized for physically ordered data (e.g., logs, time series).

* It does not offer fast random-access lookups like B+Tree or Hashing.

* Insertions require scanning and potentially restructuring blocks (splits or merges).

* Designed for space efficiency, it is not ideal for high-update workloads.

## 🧪 Summary Table – BRINIndex

Operation | Expected Time | Supports Duplicates | Notes
-- | -- | -- | --
🔍 search(key) | O(log n) + block scan | ✅ Yes | Binary search over block metadata
🔎 rangeSearch() | O(log n) + m | ✅ Yes | Only relevant blocks are scanned
➕ insert(...) | O(log n) + possible split | ✅ Yes | Block-based insert strategy
❌ delete(...) | O(log n) + m | ✅ Yes | Triggers block rebuild if needed
✏️ update(...) | O(n) | ✅ Yes | Linear scan across file

## 🧩 Status

* ✅ Fully implemented
* ❌ Not connected to DBManager by default
* 🔄 Can be integrated manually or used for standalone benchmarking
* 📂 Stored as `.brin` file alongside data files