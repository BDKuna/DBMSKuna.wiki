# 🧪 6. Experimentation

> In this section we present the performance experiments according to the rubric:  
> – Comparative tables and charts  
> – Critical analysis of results (performance, accuracy, scalability)

---

## 6.1 Multidimensional Index Experiment

**Objective:** Compare the performance of KNN‑Sequential, KNN‑RTree and KNN‑HighD for K‑NN (K=8) queries over collections of varying sizes.

> **Datasets used:**  
> N ∈ {1000, 2000, 4000, 8000, 16000, 32000, 64000}

### 6.1.1 Tabular Results

| N      | Sequential (s) | RTree (s) | HighD (s) |
|-------:|---------------:|----------:|----------:|
| 1000   | `...`          | `...`     | `...`     |
| 2000   | `...`          | `...`     | `...`     |
| 4000   | `...`          | `...`     | `...`     |
| 8000   | `...`          | `...`     | `...`     |
| 16000  | `...`          | `...`     | `...`     |
| 32000  | `...`          | `...`     | `...`     |
| 64000  | `...`          | `...`     | `...`     |
| **…**  | **…**          | **…**     | **…**     |

### 6.1.2 Graphical Results

![Execution Time vs N (linear)](/images/knn_multidim_line.png)  
*Figure 1. Execution time (seconds) vs dataset size (N).*

![Execution Time vs N (log)](/images/knn_multidim_log.png)  
*Figure 2. Execution time in logarithmic scale.*

### 6.1.3 Analysis

> **Insert your critical analysis here**, discussing:  
> – How the sequential method scales compared to RTree and HighD  
> – Impact of the index structure on the number of comparisons  
> – Effects of dimensionality and the curse of dimensionality  
> – Performance vs. scalability trade‑offs (speed‑up factors at maximum N)

---

## 6.2 Text Indexing Experiment

**Objective:** Contrast “MyIndex” (our SPIMI‑based inverted index) against PostgreSQL’s full‑text search (GIN + `ts_rank`).

> **Datasets used:**  
> N ∈ {1000, 2000, 4000, 8000, 16000, 32000, 64000}

### 6.2.1 Tabular Results

| N      | MyIndex (s)   | PostgreSQL (s) |
|-------:|--------------:|---------------:|
| 1000   | `...`         | `...`          |
| 2000   | `...`         | `...`          |
| 4000   | `...`         | `...`          |
| 8000   | `...`         | `...`          |
| 16000  | `...`         | `...`          |
| 32000  | `...`         | `...`          |
| 64000  | `...`         | `...`          |
| **…**  | **…**         | **…**          |

### 6.2.2 Graphical Results

![Text Search Time vs N (linear)](/images/text_index_line.png)  
*Figure 3. Text search time vs dataset size.*

![Text Search Time vs N (log)](/images/text_index_log.png)  
*Figure 4. Text search time in logarithmic scale.*

### 6.2.3 Analysis

> **Insert your critical analysis here**, covering:  
> – Result quality: do both methods return the same documents?  
> – Performance differences for small vs. large N  
> – Effect of ranking function (`ts_rank` vs. cosine similarity)  
> – Observations on scalability and PostgreSQL internals (GIN vs. GiST)

---

## 6.3 Conclusions and Future Work

> **Summarize the key findings** and propose future directions:  
> – Index construction optimizations (e.g. bucket layout, parallel SPIMI)  
> – Integration of pgVector/Faiss for multimedia search  
> – Strategies to mitigate the curse of dimensionality  
> – UX improvements for presenting search results
