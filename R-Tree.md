## ⚙️ General description:
The R-Tree index is used to manage 2D spatial data. This implementation is based on the `rtree` library, with custom integration into:

- Physical storage using `RecordFile`
- SQL parser and DBManager
- Auxiliary classes like `Point`, `MBR` and `Circle`

Each entry in the index is represented as a bounding box (MBR), even for individual points, which allows efficient spatial searches such as:

- Exact point queries (`search`)

- Rectangle-based range queries (`rangeSearch(MBR)`)

- Circular region queries (`rangeSearch(Circle)`)

- Nearest neighbor queries (`knnSearch`)

Persistence is also handled in this implementation. 

## 🔍 search(key):
Returns a list with the record position whose point exactly matches the `key`.

### How it works:
* The key is converted to a tuple `(x, y)` using`_parse_key.`

* The internal dictionary `_key_to_pos` is used to retrieve the associated position.

```python
def search(self, key) -> list[int]:
   pos = self._key_to_pos.get(key)
   return [] if pos is None else [pos]
```


## ❌ remove(key):
Deletes the entry associated with `key` , both from the R-Tree and the internal mapping.

### Steps:
1. The associated record position is retrieved.

2. It is removed from the R-Tree using `self.idx.delete`.

3. It is also removed from the `_key_to_pos` dictionary.

```python
def delete(self, key) -> bool:
    pos = self._key_to_pos.get(key)
    ...
    self.idx.delete(pos, bbox)
    del self._key_to_pos[key]
```

⚠️ This does not physically delete the record from the data file, it only removes its entry from the index.

## ➕ add(key, pos):
Inserts a new 2D point into the spatial index, where `key` can be a `Point`, `tuple` o `str `y `pos ` is the physical record position.

### How it works::

* The point is converted to a bounding box `(x, y, x, y)`.

* It is indexed in the R-Tree under that position.

* `_key_to_pos` is updated for later exact-match search.

```python
def insert(self, key, pos):
    x, y = self._parse_key(key)
    bbox = (x, y, x, y)
    self.idx.insert(pos, bbox)
    self._key_to_pos[key] = pos
```

## 🔎 rangeSearch (region):
Performs a spatial search. The region can be:
* An MBR (rectangle)

* A Circle defined by center and radius 

### Caso MBR:
 Uses  `self.idx.intersection(region.bounds())` to retrieve candidates.
### Circle Case:
An MBR that contains the circle is computed first. Then, points are manually filtered to keep only those truly inside the circle.
```python
if isinstance(region, MBR):
    return list(self.idx.intersection(region.bounds()))
elif isinstance(region, Circle):
    cand = list(self.idx.intersection(region.mbr()))
    ...
    if region.contains(x, y):
        res.append(pos)
```
## 📍 knnSearch(x, y, k):

Returns the `k` closest records to point `(x, y)` using spatial proximity search.

### How it works:

* The target point is converted to a degenerate bounding box `(x, y, x, y)`.

* The  `nearest()` function from `rtree` is used to find the closest `k` elements.

* Internally, the library performs an efficient search using R*-Tree heuristics.

```python
def knnSearch(self, x0: float, y0: float, k: int) -> list[int]:
    return list(self.idx.nearest((x0, y0, x0, y0), num_results=k))
```
🎯 This function enables fast and accurate queries like “What are the nearest points to this one?”

## ⚠️ Limitations and Performance Notes
 ### 📈 Insertion time variability:
During performance tests with 1000 insertions, some instability was observed in insertion times.
This behavior is due to:
* Internal R-Tree strategies: The structure may reorganize nodes due to overlaps or overflows, triggering splits or reinsertions that increase insertion time for specific keys.
* Disk persistence: Unlike in-memory structures, this R-Tree generates `.idx and .dat` files on disk. Each insertion involves physical disk writes, leading to variable latency depending on the OS and disk buffer state.
* `insert()`calls to libspatialindex: The method `self.idx.insert(...)`, triggers several internal operations (logical insert, index file update, tree adjustment), each with its own cost.
🧠 Insertions are fast on average, but some keys trigger reorganization and result in spikes.

### 💾  Persistence and reconstruction
The R-Tree index is automatically stored on disk, which allows it to be reused across system sessions:
```python
# Si existen archivos .idx y .dat, se reutiliza el índice
if os.path.exists(path + '.idx') and os.path.exists(path + '.dat'):
    self.idx = index.Index(path)
else:
    self.idx = index.Index(path, properties=props)
```
This means:
* The index doesn't need to be rebuilt from scratch on every restart.
* However, if the file is corrupted or deleted, the mapping to positions (`_key_to_pos`) is lost.
* To handle this,  `_rebuild_mapping()` is used, which re-scans the R-Tree and reconstructs the key → position mapping.

### Final Considerations
* Not suitable for high-frequency updates or deletions. `Libspatialindex` does not perform automatic vacuuming, and nodes are not compacted easily.
* Not ideal for highly dynamic data with many random insertions/deletions unless periodic maintenance is applied.
* Initial bulk insertion is significantly more efficient than inserting records one by one.



## Summary Table

Operation | Expected Time | Supports Duplicates? | Notes
-- | -- | -- | --
🔍 search(key) | O(1) via dictionary | ❌ No | Direct access if the key was previously inserted
❌ remove(key) | O(log n) | ❌ No | Removes from R-Tree and _key_to_pos, not from the data file
➕ add(key, pos) | O(log n) avg, with peaks | ❌ No | May trigger internal reorganization (splits or reinsertions)
🔎 rangeSearch() | O(log n + m) | ✅ Yes | m = number of matches; supports MBR and Circle
📍 knnSearch() | O(log n) | ✅ Yes | Returns k nearest neighbors using efficient spatial logic




