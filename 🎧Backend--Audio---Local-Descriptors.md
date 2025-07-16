Backend: Audio - Local Descriptors

This page describes how audio files are processed to generate acoustic descriptors for content-based similarity search.

## 1. Feature Extraction

- Technique: **MFCC (Mel-Frequency Cepstral Coefficients)**
- Libraries used: `librosa`, `numpy`, `scipy`
- Output: A set of feature vectors per audio file

## 2. Acoustic Codebook Construction

- Clustering algorithm: **K-Means**
- Goal: Assign each MFCC vector to the closest **acoustic word**
- Result: A dictionary of centroids (codewords)

## 3. Audio Representation

- Each audio is encoded as a **histogram of acoustic words**
- Weights are applied using **TF-IDF** to emphasize relevant patterns

## 4. Similarity Search

### 🔍 Sequential KNN

- Cosine similarity is computed between the query histogram and all stored histograms
- A **min-heap** is used to maintain the Top-K most similar results

### 🧠 Inverted Index KNN

- An inverted index is built based on acoustic words and their associated audio files
- Allows faster lookups compared to the sequential baseline

## 5. Benchmarks and Results

- Time and accuracy comparisons were made between:
  - Sequential KNN
  - Inverted Index
  - FAISS (Facebook AI Similarity Search)

(Add your own graphs, tables or observations here)
