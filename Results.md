# 📈 Benchmark Results

This section presents performance metrics for the main indexing structures implemented in DBMSKuna.  
Each index was tested with **1,000 insertions** using a controlled dataset, and the following metrics were recorded:

- ⏱️ Insertion Time
- 📖 Memory Reads
- 💾 Memory Writes

---
## 🌳 B+ Tree

![BPlusTree Performance](https://github.com/user-attachments/assets/731ee4e6-48ed-4812-8294-971a43048d08)
### Observations:
- **Stable insertion time** with occasional spikes due to node splits.
- **Memory reads** increase slowly as the tree grows in height.
- **Writes** remain moderately distributed due to frequent rebalancing.

📌 Suitable for large datasets requiring efficient range queries and ordered traversal.

---
## 🌲 AVL Tree

![AVLTree Performance](https://github.com/user-attachments/assets/182b42d1-23e3-48e9-8977-91598eff20b9)
### Observations:
- Higher insertion time on average than B+Tree due to rebalancing after each insert.
- **Reads and writes** both increase steadily, with AVL requiring more rotations and updates per operation.
- The cost becomes more noticeable as the dataset grows.

📌 Best for datasets that require strict balancing and frequent searches.

---
## 🧮 Extendible Hashing

![Extendible Hashing Performance](https://github.com/user-attachments/assets/d5285844-f824-4e10-a12d-8912d2852916)

### Observations:
- Fast insertions on average (`O(1)`), but with occasional high spikes due to **bucket splits and overflow chains**.
- **Reads** are consistently high due to frequent bucket loading from disk.
- **Writes** also remain high due to creation of new buckets and serialization.

⚠️ The initial spike is caused by the one-time initialization of the root tree and first buckets.

📌 Excellent for exact-match queries on dynamic data with unpredictable growth.

---
## 🗺️ R-Tree

![RTree Performance](https://github.com/user-attachments/assets/2eeb9041-32d2-459c-bbcb-28d8a267bb2b)

### Observations:
- Insertions are generally fast but **sensitive to spatial overlap** and data distribution.
- Spikes occur when the tree performs node splits or reinserts.
- No separate read/write data here, but insertion time shows variability tied to internal reorganization.

📌 Ideal for spatial and multidimensional queries (e.g., points, rectangles).

---


