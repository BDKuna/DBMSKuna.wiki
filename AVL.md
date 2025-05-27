## ⚙️ General description:

The AVL index implements a balanced AVL tree sparse index stored persistently in a binary file. It indexes data by a specific column to support efficient search, insert, delete, and range queries with disk-based persistence.

* Nodes store key, record pointer, left/right child indices, and height.
* Balancing via AVL rotations is enforced after inserts and deletes.
* Uses fixed-size binary serialization to read/write nodes from disk.

## 🔄 Auto-balance:

Balances the tree after inserts and deletes. Implements the four AVL rotations: LL, LR, RR, and RL, ensuring logarithmic search complexity.


## 🔍 search(key):

Returns a list of record positions matching exactly the given key. It supports duplicates, so multiple records may match the key. Uses a recursive BST search enhanced by AVL balancing.


Here's a simplified version of the code!
```python
def search(key, pos=root):
    if pos == -1:
        return []
    node = read_node(pos)
    if key == node.key:
        return [node.pointer] + search(key, node.right)  # duplicates on right subtree
    elif key < node.key:
        return search(key, node.left)
    else:
        return search(key, node.right)
```


## ❌ remove(key):

Deletes the first encountered node with the given key while maintaining BST and AVL properties. Does not handle duplicates beyond the first found.


Here's a simplified version of the code!
```python
def remove(key, pos=root):
    if pos == -1:
        return pos
    node = read_node(pos)
    if key < node.key:
        node.left = remove(key, node.left)
    elif key > node.key:
        node.right = remove(key, node.right)
    else:
        if node.left == -1:
            return node.right
        elif node.right == -1:
            return node.left
        else:
            pred = find_max(node.left)
            node.key = pred.key
            node.pointer = pred.pointer
            node.left = remove(pred.key, node.left)
    update_height(node)
    return rebalance(node, pos)
```


## ➕ add(pointer, key):

Inserts a new node with the specified key and pointer as in BST, then rebalances the tree to maintain AVL properties. Supports duplicates by inserting duplicates to the right subtree.


Here's a simplified version of the code!
```python
def add(node_to_add, pos=root):
    if pos == -1:
        return write_node(node_to_add)
    node = read_node(pos)
    if node_to_add.key < node.key:
        node.left = add(node_to_add, node.left)
    else:
        node.right = add(node_to_add, node.right)
    update_height(node)
    return rebalance(node, pos)
```


## 🔎 rangeSearch(begin\_key, end\_key):

Retrieves pointers for all keys within the inclusive range `[begin_key, end_key]` by recursively traversing and pruning subtrees.


Here's a simplified version of the code!
```python
def rangeSearch(i, j, pos=root, result=None):
    if result is None:
        result = []
    if pos == -1:
        return result
    node = read_node(pos)
    if i <= node.key <= j:
        result.append(node.pointer)
    if i < node.key:
        rangeSearch(i, j, node.left, result)
    if j > node.key:
        rangeSearch(i, j, node.right, result)
    return result
```

## ⚠️ Limitations and notes:

* Disk-based, so slower than in-memory AVL trees but able to handle large datasets beyond memory size.
* No direct key update operation (must delete and insert).
* Duplicate key removal only deletes first found instance.
* Insertion may be costlier, but search performance is consistently logarithmic with rare spikes due to rebalancing.


## 📊 AVL Tree – Secondary Memory Complexity

Operation | Disk Complexity | Description
-- | -- | --
🔍 search(key) | O(log N) reads | Binary search down the tree from root to leaf. Reads one node per level.
🔎 rangeSearch(a,b) | O(log N + k) reads | Searches for the range and traverses in-order subtree with k results.
➕ insert(key, pos) | O(log N) reads + O(log N) writes | Reads and rewrites nodes during insertion and rebalancing (rotations).
❌ delete(key) | O(log N) reads + O(log N) writes | Requires path traversal and rebalancing after deletion, touching up to log N nodes.
📋 getAll() | O(N) reads | In-order traversal of the entire tree; reads all nodes.
