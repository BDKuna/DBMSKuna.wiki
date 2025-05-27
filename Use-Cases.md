# 📌 Application Scenarios

DBMSKuna is designed as an educational and experimental database system, capable of supporting multiple real-world scenarios where performance, control over file structures, and extensibility are essential. Below are the primary application contexts where DBMSKuna can be applied effectively:

---

## 1. 📂 Teaching and Learning Internal Index Structures

**Target audience:** University students in database systems courses.

**Use case:**  
DBMSKuna provides a clear, modular implementation of low-level indexing mechanisms such as B+ Trees, AVL Trees, Extendible Hashing, and R-Trees.  
Its source code and architecture make it ideal for hands-on learning in topics such as:

- File organization and record storage
- External memory indexing
- Range queries and point access
- Comparison of indexing performance

---

## 2. 🧪 Research and Prototyping of Custom Indexing Techniques

**Target audience:** Researchers and advanced students exploring new access methods.

**Use case:**  
The modular design allows adding new index types with minimal integration overhead. Researchers can prototype experimental indexing strategies or evaluate hybrid techniques over structured data in a controllable environment.

---

## 3. 🧾 Disk-Based Query Processing for Mid-Scale Datasets

**Target audience:** Developers or data engineers working with datasets that exceed RAM capacity.

**Use case:**  
When working with datasets that fit on disk but are too large for memory, DBMSKuna allows:

- Performing range queries without loading entire files
- Persisting indexed structures across sessions
- Avoiding full scans by relying on disk-based indices

This makes it suitable for tools and scripts that need **query efficiency over semi-large datasets** without depending on heavy DBMSs.

---

## 4. 🌐 Multimodal Querying (Planned Extension)

**Target audience:** Developers and students building systems that integrate different data types (e.g., spatial + text).

**Use case:**  
In future iterations, DBMSKuna will support multimodal indexing over:

- Spatial data (R-Trees)
- Textual data (inverted index, TF-IDF, cosine similarity)
- Vector embeddings (e.g., image features or word embeddings)

This will enable content-based querying in contexts such as:
- Geolocation search
- Text similarity retrieval
- KNN search on embeddings

---

## 5. ⚖️ Benchmarking Indexing Structures

**Target audience:** Students and instructors analyzing algorithmic complexity.

**Use case:**  
The system includes built-in tools to measure performance during:
- Insertions
- Searches
- Deletions

This makes it useful for comparing indexing strategies under realistic I/O constraints, helping users **visualize trade-offs** in time and memory access between structures.

---

