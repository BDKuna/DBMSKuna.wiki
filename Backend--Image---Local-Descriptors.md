# 🖼️ Backend: Image - Local Descriptors

This section presents the complete backend development for **content-based image retrieval (CBIR)** using **SIFT descriptors**, the **Bag of Visual Words model**, **TF-IDF weighting**, and multiple **KNN search strategies** (sequential, inverted index, and FAISS-HNSW). The system is fully implemented over the **Fashion Product Images Dataset**.

## ｡𖦹°‧ Flowchart 
<img width="804" height="659" alt="image" src="https://github.com/user-attachments/assets/bd4d5c9f-b178-403b-aa24-c765d95ceec6" />

---

## 👜 Dataset & Preprocessing

* **Dataset**: [Fashion Product Images Dataset (Kaggle)](https://www.kaggle.com/datasets)

> **Implemented in**: `extract_sift.py`, `image_utils.py`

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

> Implemented in: `build_histograms.py` and after that run `merge_histograms.py`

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

> Index class: `VisualInvertedIndex` in `build_inverted_index.py`
> Queried with: `knn_invertido_tfidf_stop.py`

```python
# build_inverted_index.py
for word_id, freq in enumerate(hist):
    if freq > 0:
        index.insert(word_id, img_id, int(freq))
```

```python
# visual_index.py
class VisualInvertedIndex:
    def insert(self, word_id: int, img_id: int, freq: int):
        if word_id not in self.index:
            self.index[word_id] = {}
        self.index[word_id][img_id] = freq

    def get_candidates(self, word_ids: List[int]) -> Set[int]:
        candidates = set()
        for word_id in word_ids:
            if word_id in self.index:
                candidates.update(self.index[word_id].keys())
        return candidates
```

```python
# knn_invertido_tfidf_stop.py
query_vec = tfidf_dict[QUERY_ID].reshape(1, -1)
nonzero_words = np.nonzero(query_vec)[1]
candidates_set = index.get_candidates(nonzero_words)
```

* Each visual word maps to the images in which it appears.
* The query compares **only** with these candidates (reducing cost).
* Output: `inverted_index_k{K}.pkl`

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


## ⚠️ Curse of Dimensionality in Image Retrieval

The **curse of dimensionality** refers to the various problems that arise when data lives in a high-dimensional space, such as:

- Sparsity of feature vectors
- Increased distance between points (loss of discrimination)
- Inefficient indexing and similarity search

In our case, we faced this phenomenon when increasing the number of **visual words** (`K`) in our **Bag of Visual Words + TF-IDF** pipeline.

---

### 📌 Experiment: Increasing K from 100 to 1000

- With **K=100**, TF-IDF vectors have only 100 dimensions.
- With **K=1000**, vectors become **10x larger**, increasing sparsity and noise.


---

### 🔄 Dimensionality Reduction with PCA

To address this, we applied **PCA** (Principal Component Analysis) to reduce the 1000-D TF-IDF vectors to 128 dimensions.

> 📄 *Implemented in:* `pca_knn.py`

```python
pca = PCA(n_components=128)
tfidf_reduced = pca.fit_transform(tfidf_matrix)
```
We noticed:

<img width="1074" height="531" alt="image" src="https://github.com/user-attachments/assets/efeebb91-2ac2-4eb1-919b-e015ce15765d" />

## 🔹 Potential Optimizations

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

## ⚙️ Setup and Execution Guide

This section explains the steps required to run the **image**
- python image_utils.py
- python extract_sift.py
- python build_visual_dictionary.py
- python train_kmeans.py
- python build_histograms.py
- python merge_histograms.py
- python tf_idf.py
- python knn_secuencial_tfidf.py
- python build_inverted_index.py
- This module contains the VisualInvertedIndex class
   visual_index.py
- knn_invertido_tfidf_stop.py
- benchmark_knn.py
📌 Make sure to configure paths and K (visual words) consistently across scripts.
If you see a library that wasn't in the requirements, we're sorry, please install it with pip.
---

