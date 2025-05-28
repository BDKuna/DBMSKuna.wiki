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


## Comparision between indexes:

### 🕒 Execution Time Comparison
The following charts show the execution time (in seconds, log scale) for the most common operations with different dataset sizes (100, 1000, and 10000 records):

![bd1](https://github.com/user-attachments/assets/a837ec01-555b-4ffc-b480-3146dfaa09b3)
![bd2](https://github.com/user-attachments/assets/9c627468-7644-47f2-bff7-8a682bdbf5c0)
![bd3](https://github.com/user-attachments/assets/aa3e9814-fb90-4071-bc4a-de6cf840bccc)
 

#### 📊 Operations evaluated:

* 🏗️ Index Creation

* 🔎 Range Query

* 🔼 Greater Than Query

* ⚖️ Equality Query

* 🗑️ Index Drop

#### 📈 General observations:

* 🔵 Index Creation: HASH and AVL are the most expensive due to persistence and restructuring (splits, chaining, and rotations). ISAM and B+Tree show better scalability as the dataset grows.

* 🟠 Range and Greater Queries: B+Tree and AVL are clearly superior, as they are ordered structures. HASH performs poorly since it is not designed for range searches.

* 🔴 Equality Queries: HASH is the fastest for exact match queries, as expected. B+Tree and ISAM are also competitive thanks to their internal order.

* 🟣 Index Drop: All indexes have similar (very low) times, except HASH when the bucket file is very large.


#### 📌 Conclusion:
Each index has its own specialization. For range queries or comparisons, ordered trees (B+Tree and AVL) are superior. For exact match searches, HASH is faster.

### 💾 Disk Reads Comparison
The following charts show the total number of disk reads per operation with different dataset sizes (100, 1000, and 10000 records), also in log scale.

![bd4](https://github.com/user-attachments/assets/418c645c-7ca6-48cf-86c9-3dab715cbfb7)
![bd5](https://github.com/user-attachments/assets/3ed3e59f-3195-4076-a552-dd921f70d583)
![bd6](https://github.com/user-attachments/assets/fdb7a9da-ce97-45fa-9cc8-39249e69866d)

#### 📈 General observations:

* 📥 Index Creation: HASH and AVL involve the highest number of disk reads due to multiple accesses to buckets or intermediate nodes. ISAM and B+Tree are more efficient in this aspect, with more controlled access.

* 🔎 Range and Greater Queries: Again, B+Tree, AVL, and ISAM require fewer accesses than HASH because they take advantage of data order to minimize lookups.

* ⚖️ Equality Queries: HASH is the most efficient, reducing the read to a single bucket if there is no chaining.

#### 📌 Conclusion:
Ordered structures are more efficient for complex queries, while HASH excels at equality but requires more disk I/O for its initial construction.



