## ⚙️ Descripción General
The Extendible Hash Tree (EHTree) implements a variant of dynamic hashing where the number of buckets grows in a controlled manner as collisions occur. The index is structured as a binary tree based on the prefix bits of the key's hash. Each leaf node in the tree points to a disk-resident bucket, with limited capacity and support for overflow chaining when the maximum depth is reached.

### Componentes:
* `TreeNode`: Internal or leaf node with binary prefixes that guide insertions.

* `Bucket`: Physically stores `Record(key, pointer)` entries, supporting overflow chaining.

* `FileManager`: Handles access, creation, and writing of physical  `.db` bucket files.

* `self.root`: Root node of the prefix tree, persisted in a `.tree` file.

### Basic Operation Flow:
* Hashing: A SHA-256 hash (for strings) or `hash()` (for other types) is computed from the key.

* Indexing: A binary prefix of the hash is extracted and used to navigate the tree to a leaf.

* Bucket: The corresponding bucket is accessed, and the requested operation is executed.

## 🔍 search(key):
Searches for an exact key in the index and returns its physical position in the data file if found.
### Steps:
1. Generate the binary hash of the key (`_hash_bits`).

2. Traverse the tree using the hash bits until reaching a leaf (`_find_leaf_node`).

3. Load the corresponding bucket.

4. Search sequentially within the bucket and its overflow chain.

```python
def search(self, key) -> list[int]:
    bits = self._hash_bits(key)
    leaf = self._find_leaf_node(bits)
    r = self.fm.load_bucket(leaf.bucket_id).search(key)
    return [] if r is None else [r.pointer]
```
⚡ Efficient in average case (O(1)), but may degrade if there are many chained overflow buckets.


## ❌ remove(key)
Deletes a record associated with a key if it exists. This is a logical deletion that updates the file.
### Steps:
1. Compute the key's hash and locate the corresponding bucket.

2. Delete the `Record` from the bucket and save the update.

3. If the key is in an overflow bucket that becomes empty, recycle it and update links.

```python
def delete(self, key):
    bits = self._hash_bits(key)
    leaf = self._find_leaf_node(bits)
    b = self.fm.load_bucket(leaf.bucket_id)
    if b.delete(key):
        self._save_tree()
```
♻️ Supports recycling of empty overflow buckets, but does not perform merging or tree rebalancing.

## ➕ add(key, pos):
Inserts a new record into the index, where key is the `key` and `pos` is the physical file position.

### Behavior:

* If the bucket has space, the record is inserted directly.

* If full:
> If the leaf node hasn't reached max depth: a split is performed, increasing depth and redistributing records.
> If max depth is reached: a new overflow bucket is chained.

```python
def insert(self, pointer, key):
    ...
    if b.insert(rec): return
    if leaf.level >= self.max_depth:
        # encadenar overflow
    else:
        self._split_leaf(leaf, new_rec=rec)
```
📌 Insertions may trigger partial tree restructuring and creation of new physical buckets.


## 🔎 rangeSearch(lo, hi)
Finds all records with keys in the `[lo, hi]` range.

### Implementation:
* Does not use the tree or buckets structurally.
* Performs a full scan of the index (`get_all`)  and filters results in memory.

``` python
for rec in self.get_all():
    if lo <= rec.key <= hi:
        out.append(rec.pointer)
```
This implementation is expensive (`O(n)`) and included primarily for compatibility with the system and testing purposes.

## ⚠️ Limitations and Performance Observations

### 📊 Variability in Insertion Performance
Performance graphs show that Extendible Hash Tree (green line) exhibits significant spikes in insertion time and memory reads. This is caused by several factors inherent to the dynamic and persistent design of the index.

### 🔁 Cost of Splits and Rehashing
When a bucket is full, the corresponding leaf node is split, which involves:
* Creating new (`TreeNode`) instances in the tree.
* Redistributing all records across new buckets.
* Writing multiple buckets to disk (high read/write intensity).

These events lead to the spikes seen in:

* Chart: Memory reads per insertion comparison between B+Tree, AVL, and EHTree. Extendible Hash shows more variability due to splits and access to chained buckets.

### 💾 Persistence and Disk Access
Each insert, search, or delete operation involves:
* Reading/writing the bucket on disk via `FileManager`.
* Updating the tree (`.tree`)  if structural changes occur.
This introduces I/O overhead that is not present in purely in-memory structures.

### ♻️ Maximum depth chaining
* If a bucket becomes full and the leaf node has reached `max_depth`, overflow chaining is used.
* This strategy may lead to linear search in long bucket chains if many collisions occur.
* Although this doesn’t always affect average times, the second graph shows random read spikes likely due to deep chained accesses.

### 🧱 Initialization Overhead
A noticeable insertion spike occurs at the beginning of the test due to the one-time cost of initializing the index structure. This includes:

* Creating the root TreeNode and its first two children (for bit prefixes `'0'` and `'1'`)
* Allocating and writing the first two physical bucket files on disk (`.db`)
* Serializing the prefix tree to disk (`.tree`)
* Instantiating and writing the header for the `FileManager` storage file
All of this happens during the first insertion, making it significantly more expensive than the rest.

🧠 Although this spike is not representative of long-term performance, it is expected in persistent systems where structure initialization is done lazily (on-demand at first insert). In a production-grade setup, this can be separated into a setup phase (`init()` or `warm_up()`).

## 📋 Operation Summary – Extendible Hash Tree (EHTree)


Operation | Disk Complexity | Description
-- | -- | --
🔍 search(key) | O(1) reads (expected) | Direct access via bit prefix and one bucket read. Traverses tree depth-wise, but shallow.
🔎 rangeSearch(a,b) | O(N) reads | Performs full scan across all buckets and filters in memory.
➕ insert(key, pos) | O(1) reads/writes (avg) O(log N) (worst case) | Fast unless split occurs, which may recurse; still depth remains bounded.
❌ delete(key) | O(1) reads/writes | Locates and deletes from the appropriate bucket; may recycle overflow chains.
📋 getAll() | O(N) reads | Scans and merges all buckets recursively.



🧠 Notes:
Buckets are stored as fixed-size disk pages and may overflow into chained buckets (handled efficiently).

The directory tree grows only as needed, keeping insertion fast on average.

Range queries are inefficient (linear scan) due to lack of ordering — this is the tradeoff for fast point queries.

