## ⚙️ General Description

The **BPlusTree** index is an **unclustered B+ Tree** stored persistently in a binary file. It indexes data by a specific column to support efficient `search`, `insert`, and `rangeSearch` operations with **disk-based persistence**.

---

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

---

## 🔄 Auto-balancing

The tree automatically rebalances itself after insertions to maintain logarithmic time complexity. This keeps operations efficient even as the tree grows.

---

## 🔍 `search(key)`

Returns a list of pointers (positions) for all records that match the given `key`.

---

## ❌ `remove(key)` – *Not implemented*

Deletion is **not supported** due to the complexity involved. In theory, deletion would require:

1. Finding and removing the key from a leaf node.
2. Handling **underflows** (nodes with fewer than `m/2` keys) by borrowing from siblings or merging nodes.
3. Possibly updating or removing keys from internal nodes, with potential recursive merges up the tree.

Handling all edge cases, especially when internal nodes disappear, proved too complex to implement reliably, so deletion was omitted.

---

## ➕ `insert(pointer, key)`

Inserts a new `(key, pointer)` pair into the B+ Tree.  
⚠️ **Note**: The implementation does **not support duplicate keys**. Too many attempts to insert duplicate keys can corrupt the tree structure.

---

## 🔎 `rangeSearch(begin_key, end_key)`

Returns all pointers for keys within the **inclusive range** `[begin_key, end_key]`.  
The search starts at `begin_key` and continues through linked leaf nodes using `nextNode` until `end_key` is reached or exceeded.

---

## ⚠️ Limitations & Notes

- The tree is **disk-based**, so the entire structure is not kept in RAM.
- **Deletion is not implemented**.
- **Duplicate key insertions are not supported**, and can break the structure.
- **Excellent performance** for range queries compared to other index types, thanks to leaf-level linked nodes.
- Efficient read/write access with **minimal I/O operations** on secondary storage.
