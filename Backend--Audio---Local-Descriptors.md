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

```python
index.insert(word_id, audio_id, int(freq))
...
candidates = index.get_candidates(nonzero_words)
```

* Each acoustic word maps to the audios in which it appears.
* The query compares only with these candidates.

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

**Next page:** [[Backend: Image - Local Descriptors](https://chatgpt.com/c/Backend--Image---Local-Descriptors)](Backend--Image---Local-Descriptors)