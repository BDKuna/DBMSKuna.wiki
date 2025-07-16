# 🖼️ Backend: Image - Local Descriptors

This section presents the complete backend development for **content-based image retrieval (CBIR)** using **SIFT descriptors**, the **Bag of Visual Words model**, **TF-IDF weighting**, and multiple **KNN search strategies** (sequential, inverted index, and FAISS-HNSW). The system is fully implemented over the **Fashion Product Images Dataset**.

---

## 👜 Dataset & Preprocessing

* **Dataset**: [[Fashion Product Images Dataset (Kaggle)](https://www.kaggle.com/datasets)](https://www.kaggle.com/datasets)
* **Implemented in**: `extract_sift.py`, `image_utils.py`

```python
# Validate and resize images
img = cv2.imread(path)
img = cv2.resize(img, (224, 224))
```

* **Check image validity**: Using `verificar_dimensiones()`
* **Filter valid metadata**: With `asociar_con_metadatos()`

All images were resized and aligned with their metadata prior to descriptor extraction.

---

## 🔍 Local Descriptor Extraction: SIFT

> Implemented in: `extract_sift.py`

```python
sift = cv2.SIFT_create()
keypoints, descriptors = sift.detectAndCompute(img, None)
```

* Extracted SIFT descriptors from each image.
* Descriptors saved as `.npy` files in `descriptors/`.

---

## 🔄️ Visual Vocabulary: KMeans Clustering

> Implemented in: `build_visual_dictionary.py`

```python
kmeans = KMeans(n_clusters=K, random_state=42, n_init='auto')
kmeans.fit(descriptor_matrix)
```

* Descriptors from all images stacked into a matrix `all_descriptors.npy`.
* KMeans trained with `K=100`, `K=500`, and `K=1000`.
* Output: `visual_words_k{K}.pkl` with learned visual words (centroids).

---

## 🔹 Image Representation: Bag of Visual Words (BoVW)

> Implemented in: `build_histograms.py`

```python
words = kmeans.predict(desc)
hist = np.bincount(words, minlength=K)
```

* Each descriptor is assigned to the closest centroid.
* Histograms count the frequency of visual words.
* Output: `.npy` files, later merged as `histograms_k{K}.pkl`

---

## 🔢 TF-IDF Weighting

> Implemented in: `tf_idf.py`

```python
tf = vec / (np.sum(vec) + 1e-9)
idf = np.log((1 + N) / (1 + df)) + 1
tfidf = tf * idf
```

* Each histogram is normalized by term frequency.
* Then scaled using global inverse document frequency.
* Output: `tfidf_k{K}.pkl`, used for similarity search.

---

## 🔍️ KNN Search: Sequential & Inverted

### 🔍 Sequential KNN

> Implemented in: `knn_secuencial_tfidf.py`

```python
query_vec = tfidf_transform(query_hist, idf_vector)
sim = cosine_similarity(query_vec, vec)[0][0]
```

* Computes cosine similarity between the query and all TF-IDF vectors.
* Returns Top-K most similar image IDs.

### 📁 Inverted Index KNN

> Index class: `VisualInvertedIndex` in `visual_index.py`
> Built with: `build_inverted_index.py`
> Queried with: `knn_invertido_tfidf_stop.py`

#### 🔧 visual\_index.py

```python
class VisualInvertedIndex:
    def __init__(self):
        self.index = {}  # word_id → {img_id: freq}

    def insert(self, word_id, img_id, freq):
        if word_id not in self.index:
            self.index[word_id] = {}
        self.index[word_id][img_id] = freq

    def get_candidates(self, word_ids):
        candidates = set()
        for word_id in word_ids:
            if word_id in self.index:
                candidates.update(self.index[word_id].keys())
        return candidates

    def save(self, path):
        with open(path, 'wb') as f:
            pickle.dump(self.index, f)

    @classmethod
    def load(cls, path):
        with open(path, 'rb') as f:
            data = pickle.load(f)
        obj = cls()
        obj.index = data
        return obj
```

#### 🛠️ build\_inverted\_index.py

```python
index = VisualInvertedIndex()

for fname in tqdm(files):
    path = os.path.join(HIST_FOLDER, fname)
    hist = np.load(path)
    if hist is None or len(hist) == 0:
        continue
    img_id = int(os.path.splitext(fname)[0])
    for word_id, freq in enumerate(hist):
        if freq > 0:
            index.insert(word_id, img_id, int(freq))

index.save(OUT_PATH)
```

* Reads each histogram and inserts non-zero frequencies into the index.
* Output: `visual_index_k{K}.pkl`

#### 🔎 knn\_invertido\_tfidf\_stop.py

```python
index = VisualInvertedIndex.load(INDEX_PATH)
query_vec = tfidf_dict[QUERY_ID].reshape(1, -1)
nonzero_words = np.nonzero(query_vec)[1]
candidates = index.get_candidates(nonzero_words)

candidates_vectors = []
candidates_ids = []
for img_id in candidates:
    if str(img_id) == QUERY_ID:
        continue
    vec = tfidf_dict.get(str(img_id))
    if vec is not None:
        candidates_ids.append(img_id)
        candidates_vectors.append(vec)

candidates_matrix = np.stack(candidates_vectors)
similarities = cosine_similarity(query_vec, candidates_matrix)[0]

# Get Top-K
top_indices = similarities.argsort()[::-1][:8]
```

* Loads index and filters candidates based on query histogram.
* Only candidate images are compared.
* Improves search efficiency over full linear scan.

---

## 🔢 Fast Search: FAISS (HNSW)

> Implemented in: `benchmark_knn.py`

```python
faiss_index = faiss.IndexHNSWFlat(d, 32)
faiss_index.add(tfidf_matrix)
D, I = faiss_index.search(query_vec, top_k)
```

* FAISS performs **approximate nearest neighbor search**.
* Ideal for large-scale datasets.

---

## ⚖️ Benchmarking

> Implemented in: `benchmark_knn.py`

### Methods Compared:

* `Sequential TF-IDF KNN`
* `Inverted Index TF-IDF KNN`
* `FAISS HNSW`

```bash
N = 1000  | Sec: 0.422s | Inv: 0.045s | FAISS: 0.021s
N = 2000  | Sec: 0.812s | Inv: 0.051s | FAISS: 0.023s
...
```

* Performance recorded across different dataset sizes.
* FAISS showed best scalability.

---

## ⚠️ Limitations & Optimization

### 🔹 Curse of Dimensionality

* Visual words histograms (e.g., K=1000) yield high-dimensional vectors.
* Cosine similarity loses precision in sparse spaces.
* Indexing cost increases significantly.
* The same limitation applies to **audio TF-IDF histograms**, especially when using high-resolution MFCC bins.

### 🔹 Potential Optimizations

1. **SPIMI (Single-Pass In-Memory Indexing)**:

   * Currently, the inverted index for both image and audio is built in memory.
   * Using SPIMI would reduce memory consumption by flushing intermediate blocks to disk.
   * Especially valuable for large datasets (>100k samples).

2. **Efficient Storage Formats**:

   * Replace `pickle` with `HDF5` or `Zarr` for structured binary storage.
   * Indexed access and compression would enhance scalability.

3. **Dimensionality Reduction (Image & Audio)**:

   * Use `PCA` or `Autoencoders` on TF-IDF vectors to reduce their dimensionality.
   * Reduces both memory and computational load with minimal performance loss.

4. **Parallelization and Batching**:

   * Histogram extraction, TF-IDF transformation, and similarity comparisons can be parallelized.
   * GPU acceleration for feature extraction (e.g., SIFT via CUDA-SIFT).

5. **Enhanced Index Structures**:

   * Extend inverted index with document frequency statistics to support better pruning.
   * Hybrid indexes (inverted + FAISS fallback).

---

## 🔍 Summary

This backend supports efficient content-based image retrieval by:

* Extracting SIFT features from images.
* Encoding them with a BoVW representation.
* Enhancing semantic precision using TF-IDF.
* Supporting fast similarity search via inverted index or FAISS.

> All data structures (`descriptors/`, `visual_words_k.pkl`, `histograms_k.pkl`, `tfidf_k.pkl`, `inverted_index_k.pkl`) are stored persistently and reused for search.

---

**Next page:** [[Backend: Text - Local Descriptors](https://chatgpt.com/c/Backend--Text---Local-Descriptors)](Backend--Text---Local-Descriptors)