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
# Load and preprocess audio
librosa.load(path, sr=22050, mono=True, duration=30)
librosa.feature.mfcc(y=y, sr=sr, n_mfcc=13)
```

---

## 🧠 Feature Extraction: MFCC

Each audio is transformed into a matrix of MFCC descriptors:

```python
def extract_mfcc_from_wav(wav_path):
    y, _ = librosa.load(wav_path, sr=22050, mono=True, duration=30)
    mfcc = librosa.feature.mfcc(y=y, sr=22050, n_mfcc=13)
    return mfcc.T
```

* **Why 13 coefficients?** This is a standard setting in speech/audio recognition, capturing spectral envelope properties.
* **Transposed** because each row becomes a feature vector per frame.

---

## 🧪 Acoustic Codebook Construction

### 🔹 Codebook Generation with KMeans

All MFCC vectors are concatenated and used to train a KMeans model:

```python
matrix = np.vstack(all_desc)
kmeans = KMeans(n_clusters=100, random_state=42, n_init='auto')
kmeans.fit(matrix)
```

* `K=100`: A balance between accuracy and sparsity.
* This codebook is later used to quantize MFCC vectors into "acoustic words".

---

## 📈 Histogram Representation (Bag of Acoustic Words)

### 🔹 Histogram Encoding

```python
def build_histogram_from_mfcc(mfcc, centroids):
    model = KMeans(n_clusters=K, init=centroids, n_init=1)
    model.fit(centroids)
    words = model.predict(mfcc)
    return np.bincount(words, minlength=K)
```

* We use a pretrained KMeans model (using centroids from the codebook).
* Each descriptor is assigned to a cluster (acoustic word).
* The histogram counts how many times each word appears in the audio.

---

## 🌟 TF-IDF Weighting

To reduce the effect of common acoustic words, we apply TF-IDF:

```python
idf = np.log((1 + N) / (1 + df)) + 1

for audio_id, vec in histograms.items():
    tf = vec / (np.sum(vec) + 1e-9)
    tfidf = tf * idf
    tfidf_vectors[audio_id] = tfidf
```

* **TF** normalizes the histogram.
* **IDF** penalizes words that are too common across audios.

---

## 🔍 KNN Search for Audio

### 🔹 Sequential KNN

```python
heap = []
for audio_id, vec in tfidf_index.items():
    sim = cosine_similarity(query_vec, vec.reshape(1, -1))[0][0]
    heapq.heappush(heap, (sim, audio_id))

top = heapq.nlargest(TOP_K, heap)
```

* Computes cosine similarity with every stored TF-IDF vector.
* Top-K maintained with a heap for efficiency.

### 🔹 Inverted Index KNN

```python
class AudioInvertedIndex:
    def insert(self, word_id, audio_id, freq):
        if word_id not in self.index:
            self.index[word_id] = {}
        self.index[word_id][audio_id] = freq
```

```python
# Query phase
nonzero_words = np.nonzero(query_hist)[0]
candidates = index.get_candidates(nonzero_words)
```

* The index maps word IDs to audio files where they occur.
* The query only compares with relevant candidate audios.

---

## 🔢 Benchmark & Performance Evaluation

> Benchmark script: `benchmark_knn_audio.py`

Tested methods:

* Sequential KNN
* Inverted Index KNN
* FAISS (HNSW-based approximate nearest neighbor)

```python
faiss_index = faiss.IndexHNSWFlat(dim, 32)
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

---

## 🔎 Summary

This pipeline successfully implements an acoustic retrieval system that:

* Uses MFCC for robust feature extraction.
* Encodes audio files into vector histograms.
* Applies TF-IDF for semantic weighting.
* Supports efficient KNN queries using inverted indexing or FAISS.

> This fulfills the full-text and multimedia indexing criteria for audio as required in the project rubric.

---

**Next page:** [[Backend: Image - Local Descriptors](https://chatgpt.com/c/Backend--Image---Local-Descriptors)](Backend--Image---Local-Descriptors)