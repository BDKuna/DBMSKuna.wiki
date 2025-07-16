# 🧠 Backend: Local Descriptors

This section documents the backend implementation for managing local descriptors in multimedia databases. Unlike structured text, objects such as images or audio files are represented using feature vectors that capture their most relevant content-based characteristics.

The general pipeline includes:

- Extraction of local descriptors (visual or acoustic)
- Construction of a codebook (visual or acoustic dictionary)
- Representation of objects as weighted histograms (TF-IDF)
- Efficient similarity search using sequential or inverted index-based KNN

The procedures for **audio** and **images** are described separately:

---

## 🎵 Audio

Learn about the acoustic descriptor pipeline here:  
👉 [Backend: Audio - Local Descriptors](Backend--Audio---Local-Descriptors)

---

## 🖼️ Images

Learn about the visual descriptor pipeline here:  
👉 [Backend: Image - Local Descriptors](Backend--Image---Local-Descriptors)
