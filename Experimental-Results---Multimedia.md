# 🧪 7. Multimedia Search Experiments

## 7.1 Text Retrieval Experiment

**Objective:** Evaluate our custom **InvertedIndex** against PostgreSQL full‑text search (GIN & GiST indexes).

> **Dataset sizes (N):** 1000, 2000, 4000, 6000, 8000, 10000, 14000, 14828

### 7.1.1 Graphical Results

<p float="left">
  <img width="1000" height="600" alt="time_plain" src="https://github.com/user-attachments/assets/a1365597-5b12-44ce-92a7-7a7f1f58a87f" />
  <img width="1000" height="600" alt="time_web" src="https://github.com/user-attachments/assets/c97e364c-23eb-4a6b-ac8d-86f3b12f2b70" />
  <img width="1000" height="600" alt="time_custom" src="https://github.com/user-attachments/assets/3563183e-7a42-4ff5-8144-7be20077c240" />
</p>
*Figure 1.* Search time (ms) vs dataset size for **plain**, **web**, and **custom** query modes.

<p float="left">
  <img width="1000" height="600" alt="jaccard_avg_plain_top5" src="https://github.com/user-attachments/assets/c42883b3-ba65-4cda-9170-87ed0b0433e7" />
  <img width="1000" height="600" alt="jaccard_avg_web_top5" src="https://github.com/user-attachments/assets/d9ea9d1e-cc65-4ddf-ba12-5f19d2a5499f" />
  <img width="1000" height="600" alt="jaccard_avg_custom_top5" src="https://github.com/user-attachments/assets/7823ce28-253e-4c31-84e0-ee31d413dbe7" />
</p>
*Figure 2.* Jaccard similarity of top‑5 result sets (InvertedIndex vs PostgreSQL).

### 7.1.2 Observations

> – **Latency:** PostgreSQL+GIN remains under 10 ms up to 15 k docs; InvertedIndex rises from ~7 ms to ~30 ms.  
> – **Ranking:** `ts_rank_cd` adds ~10–20 % overhead vs `ts_rank`; the **custom** bag‑of‑words mode is the slowest.  
> – **Index type:** GiST is ~5–6 ms vs GIN’s ~3–5 ms (mid‑sized N).  
> – **Result quality:** Exact‑match ≈ 0 %; Jaccard drops from ~0.13 at N=1 000 to ~0.05 at N≈15 k.  
> – **Scalability:** PostgreSQL’s sublinear growth contrasts with InvertedIndex’s linear behaviour.

### 7.1.3 Conclusions

> PostgreSQL full‑text search (GIN + `ts_rank`) outperforms our custom index by ~3–15×. Its ranking (term frequency, cover density) yields low overlap (Jaccard ~0.1 → 0.05) with a pure TF‑IDF approach. For production-scale retrieval (>10 k docs), prefer PostgreSQL; the custom index can serve small corpora but needs richer scoring (proximity, phrase handling) to match PostgreSQL’s relevance.

---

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