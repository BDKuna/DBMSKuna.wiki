# 🧪 7. Multimedia Search Experiments

> In this section we evaluate the performance of our multimedia retrieval methods (images and audio) using KNN‑Sequential, KNN‑Inverted Index, and KNN‑HNSW (FAISS).  
> – Comparative charts  
> – Critical observations and conclusions

---

## 7.2 Image Retrieval Experiment

**Objective:** Measure search time of three KNN approaches on image feature vectors.

> **Dataset sizes (N):** 1000, 2000, 4000, 8000, 16000, 32000, 44417

### 7.2.1 Graphical Results

<img width="989" height="617" alt="imagen" src="https://github.com/user-attachments/assets/07238188-ccb1-4e64-98c9-0f106d450737" />
*Figure 1. Search time (seconds) vs dataset size for image retrieval.*

### 7.2.2 Observations

> – **Sequential**: grows linearly from 0.322 s to 14.789 s.  
> – **Inverted**: near‑constant low latency (0.006 s–0.115 s).  
> – **HNSW (FAISS)**: moderate growth, from 0.015 s to 2.386 s.  
> – At N = 44417, inverted index is ~130× faster than sequential.  
> – HNSW outperforms sequential by ~6× at large N but lags inverted by ~20×.

### 7.2.3 Conclusions

> The inverted‑index approach delivers the best performance and scalability for image retrieval, maintaining sub‑100 ms responses even at tens of thousands of items. HNSW (FAISS) offers a balance of speed and approximate accuracy, while brute‑force sequential search becomes impractical beyond a few thousand images.

---

## 7.3 Audio Retrieval Experiment

**Objective:** Compare KNN search times on audio features using the same three methods.

> **Dataset sizes (N):** 1000, 2000, 3000, 4000, 5000, 6000, 7994

### 7.3.1 Graphical Results

<img width="989" height="590" alt="imagen" src="https://github.com/user-attachments/assets/272ed14b-2fec-4498-861b-5eac68c689cc" />
*Figure 2. Search time (seconds) vs dataset size for audio retrieval.*

### 7.3.2 Observations

> – **Sequential**: increases from 0.364 s to 2.942 s.  
> – **Inverted**: stable around 0.020 s–0.028 s.  
> – **HNSW (FAISS)**: grows from 0.019 s to 0.094 s.  
> – Inverted index outperforms FAISS by ~2× at higher N.  
> – Both inverted and HNSW drastically reduce latency compared to sequential.

### 7.3.3 Conclusions

> The inverted‑index method again shows the lowest constant‑time performance, making it highly suitable for real‑time audio search. FAISS (HNSW) provides slightly higher approximation quality at the cost of increased query time. Sequential KNN is not viable for large‑scale audio retrieval.

---
