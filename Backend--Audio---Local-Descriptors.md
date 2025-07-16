# 🎵 Backend: Audio - Local Descriptors

This section describes the complete development pipeline for implementing **content-based similarity search in audio**, using local descriptors (MFCC) and efficient indexing strategies. The system replicates the visual pipeline, adapted to the audio domain, and meets all requirements of the project guidelines.

---

## 🌍 Dataset & Preprocessing

* **Dataset Used**: [[Spotify Audio Features & Lyrics](https://www.kaggle.com/datasets/imuhammad/audio-features-and-lyrics-of-spotify-songs)](https://www.kaggle.com/datasets/imuhammad/audio-features-and-lyrics-of-spotify-songs)
* **Format**: `.mp3` files, each with metadata.
* **Audio Preprocessing**:

  * Converted to **mono** and resampled to **22050 Hz**.
  * Duration normalized to **30 seconds**.
  * Output: Clean audio ready for MFCC extraction.

> Implemented in: `extract_mfcc_audio.py`

```python
def extraer_mfcc(path):
    y, _ = librosa.load(path, sr=SAMPLE_RATE, mono=True, duration=DURATION)
    mfcc = librosa.feature.mfcc(y=y, sr=SAMPLE_RATE, n_mfcc=N_MFCC)
    return mfcc.T
```

All MFCCs are saved as `.npy` files in `mfcc_descriptors/`, each named after the corresponding audio ID.

---

## 🧠 Feature Extraction: MFCC

After extraction, all descriptors are indexed for use in clustering:

> Implemented in: `build_audio_index.py`

```python
index[audio_id] = mfcc
```

The output is stored in `mfcc_index.pkl`, a dictionary mapping each audio ID to its MFCC matrix.

---

## 🧪 Acoustic Codebook Construction

### 🔹 KMeans Clustering (Codebook)

> Implemented in: `build_audio_codebook.py`

```python
kmeans = KMeans(n_clusters=K, random_state=42, n_init='auto', verbose=1)
kmeans.fit(matrix)
```

* Descriptors are stacked from up to 1,000,000 frames to form the training matrix.
* Output: `codebook_audio_k100.pkl`, storing the 100 centroids as acoustic words.

---

## 📈 Histogram Representation (Bag of Acoustic Words)

### 🔹 Building Histograms per Audio

> Implemented in: `build_histograms.py`

```python
words = kmeans.predict(mfcc)
hist = np.bincount(words, minlength=K)
histograms[audio_id] = hist
```

* For each audio's MFCC, cluster labels are predicted.
* A histogram of word frequencies is computed.
* Output: `histograms_audio_k100.pkl`

---

## 🌟 TF-IDF Weighting

> Implemented in: `tf_idf_audio.py`

```python
idf = np.log((1 + N) / (1 + df)) + 1

tf = vec / (np.sum(vec) + 1e-9)
tfidf = tf * idf
tfidf_vectors[audio_id] = tfidf
```

* Each histogram is normalized by term frequency (TF) and scaled by inverse document frequency (IDF).
* Output: `tfidf_audio_k100.pkl`, mapping audio IDs to TF-IDF vectors.

---

## 🔍 KNN Search for Audio

### 🔹 Sequential KNN

> Implemented in: `knn_secuencial_audio.py`

```python
query_vec = tfidf_transform(hist, idf_vector).reshape(1, -1)

for audio_id, vec in tfidf_index.items():
    sim = cosine_similarity(query_vec, vec.reshape(1, -1))[0][0]
    heapq.heappush(heap, (sim, audio_id))
```

* Uses `heapq.nlargest` to retrieve Top-K similar audios.
* Query MFCC is converted to TF-IDF vector on the fly.

### 🔹 Inverted Index KNN

> Index defined in: `audio_index.py`
> Built with: `build_audio_inverted_index.py`
> Queried with: `knn_invertido_audio.py`

#### 🔧 audio\_index.py

```python
class AudioInvertedIndex:
    def __init__(self):
        self.index = {}  # word_id -> {audio_id: frequency}

    def insert(self, word_id, audio_id, freq):
        if word_id not in self.index:
            self.index[word_id] = {}
        self.index[word_id][audio_id] = freq

    def get_candidates(self, word_ids):
        candidates = set()
        for word in word_ids:
            if word in self.index:
                candidates.update(self.index[word].keys())
        return candidates

    def save(self, path):
        with open(path, "wb") as f:
            pickle.dump(self.index, f)

    @classmethod
    def load(cls, path):
        with open(path, "rb") as f:
            data = pickle.load(f)
        obj = cls()
        obj.index = data
        return obj
```

#### 🛠️ build\_audio\_inverted\_index.py

```python
with open(HIST_PATH, "rb") as f:
    histograms = pickle.load(f)

index = AudioInvertedIndex()

for audio_id, hist in histograms.items():
    for word_id, freq in enumerate(hist):
        if freq > 0:
            index.insert(word_id, audio_id, int(freq))

index.save(INDEX_PATH)
```

* Takes each histogram and inserts non-zero frequencies into the inverted index.
* Saves the full structure into `audio_index_k100.pkl`

#### 🔎 knn\_invertido\_audio.py

```python
idf_vector = ...
index = AudioInvertedIndex.load(INDEX_PATH)

query_hist = build_histogram_from_mfcc(mfcc, centroids)
query_tfidf = tfidf_transform(query_hist, idf_vector).reshape(1, -1)

nonzero_words = np.nonzero(query_hist)[0]
candidates = index.get_candidates(nonzero_words)

results = []
for audio_id in candidates:
    vec = tfidf_index.get(audio_id)
    if vec is not None:
        sim = cosine_similarity(query_tfidf, vec.reshape(1, -1))[0][0]
        results.append((sim, audio_id))

top = heapq.nlargest(5, results)
```

* Only audio IDs containing shared words with the query are compared.
* Significantly reduces computation cost.

---
## 🔢 Benchmark & Performance Evaluation

> Benchmark script: `benchmark_knn_audio.py`

### Compared Methods:

* **Sequential KNN** — Linear comparison against all audios
* **Inverted Index KNN** — Reduced candidate set
* **FAISS (HNSW)** — Approximate but highly scalable search

```python
faiss_index = faiss.IndexHNSWFlat(query_vec.shape[1], 32)
faiss_index.add(tfidf_subset)
D, I = faiss_index.search(query_vec, 5)
```

### ⚖️ Results Sample:

```
🎯 Benchmark KNN para Audio

N = 1000  | Sec: 0.364s | Inv: 0.027s | FAISS: 0.019s
N = 2000  | Sec: 0.784s | Inv: 0.021s | FAISS: 0.022s
N = 4000  | Sec: 1.490s | Inv: 0.021s | FAISS: 0.043s
N = 8000  | Sec: 2.942s | Inv: 0.024s | FAISS: 0.094s
```

### 📊 Key Observations:

* Inverted indexing drastically reduces computation time.
* FAISS performs best on large datasets.
* TF-IDF improves accuracy by down-weighting common acoustic patterns.

---

## 🔎 Summary

This pipeline successfully implements an acoustic retrieval system that:

* Uses MFCC for robust feature extraction.
* Encodes audio files into vector histograms.
* Applies TF-IDF for semantic weighting.
* Supports efficient KNN queries using inverted indexing or FAISS.

All outputs (`mfcc_index.pkl`, `codebook_audio_k100.pkl`, `histograms_audio_k100.pkl`, `tfidf_audio_k100.pkl`, `audio_index_k100.pkl`) are persistently stored and reused across search experiments.

> This fulfills the full-text and multimedia indexing criteria for audio as required in the project rubric.

---

## ⚠️ Limitations & Future Improvements

### 🧭 Curse of Dimensionality

* Despite dimensionality reduction via TF-IDF, feature vectors remain high-dimensional (K=100+).
* In high dimensions, distance metrics like cosine similarity become less discriminative.
* This affects accuracy in both sequential and inverted index search.
* Future work could explore **dimensionality reduction** techniques like PCA or UMAP prior to similarity search.

### 🧱 Memory and Indexing Optimizations

* Current inverted index is entirely in-memory and stored using plain Python dictionaries and pickle.
* For large datasets, memory consumption becomes a bottleneck.

✅ Possible improvements:

* Implement **SPIMI (Single-Pass In-Memory Indexing)** to write intermediate blocks to disk.
* Replace pickle with **memory-mapped formats** (e.g. NumPy `.memmap`, `HDF5`).
* Use compression (e.g. `zlib`, `lz4`) to store index files efficiently.

### 🚀 Advanced Retrieval Models

* Incorporate acoustic embedding models (e.g., wav2vec 2.0) instead of MFCCs.
* Combine local (BoAW) and global embeddings for hybrid similarity models.

---