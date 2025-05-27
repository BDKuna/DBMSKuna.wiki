## ⚙️ General Description

The **BPlusTree** index is an **unclustered B+ Tree** stored persistently in a binary file. It indexes data by a specific column to support efficient `search`, `insert`, and `rangeSearch` operations with **disk-based persistence**.

## 🌳 Node Structure

Each node in the B+ Tree can be either **internal** or a **leaf**:

- **Internal nodes** contain:
  - `m` keys
  - `m + 1` child pointers
  - `size`: the current number of keys

- **Leaf nodes** contain:
  - `m` keys
  - `m` pointers to records in the RecordFile
  - `size`: the current number of keys
  - `nextNode`: a pointer to the next leaf node (used for range queries)

## 🔄 Auto-balancing

The tree automatically rebalances itself after insertions to maintain logarithmic time complexity. This keeps operations efficient even as the tree grows.

## 🔍 `search(key)`

Returns a list of pointers (positions) for all records that match the given `key`.

## ❌ `remove(key)` – *Not implemented*

Deletion is **not supported** due to the complexity involved. In theory, deletion would require:

1. Finding and removing the key from a leaf node.
2. Handling **underflows** (nodes with fewer than `m/2` keys) by borrowing from siblings or merging nodes.
3. Possibly updating or removing keys from internal nodes, with potential recursive merges up the tree.

Handling all edge cases, especially when internal nodes disappear, proved too complex to implement reliably, so deletion was omitted.

## ➕ `insert(pointer, key)`

Inserts a new `(key, pointer)` pair into the B+ Tree.  
⚠️ **Note**: The implementation does **not support duplicate keys**. Too many attempts to insert duplicate keys can corrupt the tree structure.

## 🔎 `rangeSearch(begin_key, end_key)`

Returns all pointers for keys within the **inclusive range** `[begin_key, end_key]`.  
The search starts at `begin_key` and continues through linked leaf nodes using `nextNode` until `end_key` is reached or exceeded.

## ⚠️ Limitations & Notes

- The tree is **disk-based**, so the entire structure is not kept in RAM.
- **Deletion is not implemented**.
- **Duplicate key insertions are not supported**, and can break the structure.
- **Excellent performance** for range queries compared to other index types, thanks to leaf-level linked nodes.
- Efficient read/write access with **minimal I/O operations** on secondary storage.

## 📊 B+ Tree – Secondary Memory Complexity


Operation | Disk Complexity | Description
-- | -- | --
🔍 search(key) | O(logₙ N) reads | Traverses from root to leaf. Each internal/leaf node requires a disk read.
🔎 rangeSearch(a,b) | O(logₙ N + k) reads | Searches for the first leaf (logₙ N), then scans k keys sequentially.
➕ insert(key, pos) | O(logₙ N) reads + O(logₙ N) writes | Reads down to the target leaf and rewrites modified nodes after splits, potentially up to the root.
❌ delete(key) | ❌ Not implemented | The method is declared but has no logic, so no disk access occurs.
📋 getAll() | O(N/B) reads | Sequential scan of all leaf nodes via nextNode pointers.

🧠 Notes:
* N: number of keys in the index

* B: number of keys per node (BLOCK_FACTOR)
