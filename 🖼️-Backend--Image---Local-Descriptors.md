Backend: Image - Local Descriptors

This page outlines how images are processed using local descriptors for efficient visual similarity search.

## 1. Feature Extraction

- Methods used:
  - `SIFT` (Scale-Invariant Feature Transform)
  - Optionally: `ResNet50`, `Inception v3` for global embeddings
- Output: Set of feature vectors per image

## 2. Visual Codebook Construction

- Clustering with **K-Means**
- Each centroid represents a **visual word**

## 3. Image Representation

- Each image is encoded as a **histogram of visual words**
- **TF-IDF** weighting is applied to adjust for frequency and relevance

## 4. Similarity Search

### 🔍 Sequential KNN

- Cosine similarity between query and dataset histograms
- Efficient Top-K selection using heap structures

### 🧠 Inverted Index KNN

- Visual words are used to build an inverted index linking images
- Search times are significantly reduced

## 5. Results and Performance

- Benchmarked against:
  - Sequential baseline
  - Inverted Index
  - FAISS and PostgreSQL + pgVector
- Includes discussion on **curse of dimensionality**

(Include performance charts, timing results, and conclusions here)
