# NATIONAL NEWS INTELLIGENCE
### Intelligent Information Retrieval for National News

<p align="center">
  <b>Smart News Search and Retrieval System</b>
</p>

---

## About The Project

**National News Intelligence** merupakan aplikasi pencarian dan temu kembali informasi berbasis web yang dikembangkan untuk menemukan artikel berita Kompas TV kategori Nasional berdasarkan relevansi kata kunci pencarian.

Sistem ini mengimplementasikan tiga metode Information Retrieval, yaitu **TF-IDF, Cosine Similarity, dan BM25** untuk menganalisis relevansi dan menghasilkan pemeringkatan dokumen secara sistematis.

Melalui aplikasi ini, pengguna dapat melakukan pencarian berita, mengeksplorasi koleksi artikel, serta membandingkan hasil pencarian dari berbagai metode.

## Key Features

- **Intelligent News Search** — Pencarian artikel berdasarkan kata kunci.
- **TF-IDF Retrieval** — Pembobotan kata berdasarkan karakteristik dokumen.
- **Cosine Similarity** — Pengukuran kemiripan query dengan dokumen.
- **BM25 Ranking** — Pemeringkatan dokumen berdasarkan relevansi.
- **Method Comparison** — Perbandingan hasil pencarian dari ketiga algoritma.
- **News Exploration** — Eksplorasi koleksi artikel berita.
- **Interactive Dashboard** — Visualisasi informasi dan hasil pencarian.

## Models & Algorithms

### 1. TF-IDF (Term Frequency–Inverse Document Frequency)

Metode pembobotan kata untuk mengukur tingkat kepentingan suatu istilah dalam dokumen berdasarkan frekuensi kemunculannya.

### 2. Cosine Similarity

Metode pengukuran kemiripan antara query pencarian dan dokumen berdasarkan sudut antara dua vektor.

### 3. BM25 (Best Matching 25)

Algoritma pemeringkatan dokumen yang mempertimbangkan frekuensi istilah, panjang dokumen, dan distribusi kata dalam koleksi dokumen.

## System Workflow

1. News Data Collection
2. Text Preprocessing
3. Document Representation
4. Query Processing
5. Information Retrieval
6. Relevance Scoring
7. Document Ranking
8. Search Results Presentation

## Technology Stack

| Technology | Function |
|---|---|
| Python | Programming Language |
| Streamlit | Web Application |
| Pandas | Data Processing |
| NumPy | Numerical Computation |
| Scikit-learn | TF-IDF & Cosine Similarity |
| Rank-BM25 | BM25 Retrieval |
| CSS | User Interface Design |

## Dataset

Sistem menggunakan kumpulan artikel berita Kompas TV kategori Nasional sebagai sumber data pencarian.

Informasi yang terdapat dalam dataset meliputi:

- `doc_id` — Identitas dokumen.
- `title` — Judul artikel berita.
- `url` — Tautan sumber artikel.
- `content` — Isi artikel berita.
- `crawl_date` — Tanggal pengumpulan data.

## Research Objectives

- Mengembangkan sistem temu kembali informasi pada artikel berita.
- Mengimplementasikan metode TF-IDF, Cosine Similarity, dan BM25.
- Menganalisis relevansi hasil pencarian berdasarkan query pengguna.
- Membandingkan karakteristik hasil pemeringkatan dari setiap metode.
- Mengembangkan aplikasi pencarian berita yang interaktif dan informatif.

## Future Development

- Pengembangan semantic search.
- Penambahan koleksi dokumen berita.
- Implementasi evaluasi Precision@K, Recall@K, dan MAP.
- Pengembangan visualisasi analisis pencarian.
- Integrasi model Natural Language Processing.

## Author

**Bintang Nazwar**

Informatics Engineering  
Universitas Muhammadiyah Malang

## License

Developed for academic and educational purposes.

---

<p align="center">
  <b>NATIONAL NEWS INTELLIGENCE</b><br>
  Intelligent Search. Relevant Information. Better Discovery.
</p>
