# Analisis Jejaring Produk Amazon Co-Purchase Network

> Tugas Besar Analisis Jejaring Sosial — Program Studi Informatika, Universitas Telkom 2026

Penelitian ini menyajikan analisis jejaring sosial komprehensif pada dataset **Amazon0505** dari Stanford Network Analysis Project (SNAP). Pipeline mencakup analisis topologi, sentralitas, deteksi komunitas, simulasi viral marketing, dan analisis robustness jaringan.

---

## Dataset

**Amazon0505** — Stanford Network Analysis Project (SNAP)
- Link: https://snap.stanford.edu/data/amazon0505.html
- 410.236 node (produk) dan 3.356.824 directed edges
- Edge (u, v) berarti produk u sering dibeli bersama produk v
- Dikonversi ke undirected graph untuk analisis

---

## Pipeline Analisis

```
Load Dataset -> Analisis Struktur -> Sentralitas -> Deteksi Komunitas -> Simulasi IC -> Robustness
```

### 1. Analisis Struktur Jaringan
- Metrik dasar: nodes, edges, density, average degree, clustering coefficient
- Diameter dan average path length (estimasi BFS 8.000 node)
- Distribusi degree: power-law fitting (gamma ~ 2.31), CDF, boxplot

### 2. Analisis Sentralitas
Lima metrik sentralitas dihitung untuk identifikasi hub nodes:
- Degree Centrality
- PageRank
- Eigenvector Centrality
- Closeness Centrality (BFS sample 12K node)
- Betweenness Centrality (approximate, k=200, BFS sample 50K node, GPU cuGraph)

### 3. Deteksi Komunitas
- **Louvain** pada full graph (410K node) dengan random_state=42
- **Girvan-Newman** pada subgraf 1.500 node sebagai pembanding apple-to-apple
- Hasil: 170 komunitas, modularity Q = 0.8774

### 4. Simulasi Viral Marketing (Independent Cascade)
- 20 iterasi Monte Carlo per konfigurasi
- Dua strategi seed: Top-10 PageRank vs Random-10
- Variasi propagation probability p = 0.05 sampai 0.30
- Temuan: transisi kritis pada p = 0.10 (rasio 726.9x -> 1.0x)

### 5. Analisis Robustness
- Targeted attack: penghapusan kumulatif node 593, 977, dan 89
- Metrik: perubahan ukuran LCC dan jumlah connected components

---

## Hasil Utama

| Temuan | Nilai |
|---|---|
| Sifat jaringan | Scale-free dan Small-world |
| Power-law exponent | gamma ~ 2.31 |
| Diameter (estimasi) | 4 hops |
| Avg. Path Length (estimasi) | 2.94 hops |
| Hub Universal | Node 593 (rank 1 di semua 4 metrik) |
| Jumlah komunitas (Louvain) | 170 |
| Modularity (Louvain) | 0.8774 |
| IC Seed Advantage (p=0.05) | 726.9x (top-PR vs random) |
| LCC setelah hapus 3 hub | 99.999% (turun < 0.001%) |

---

## Cara Menjalankan

### Requirements

```bash
pip install networkx python-louvain matplotlib numpy pandas scipy
```

Untuk akselerasi GPU (betweenness centrality) — hanya Linux/WSL2 dengan CUDA:

```bash
pip install cudf-cu12 cugraph-cu12 --extra-index-url https://pypi.nvidia.com
```

> Catatan: cuGraph tidak support Windows. Notebook sudah menyediakan CPU fallback otomatis.

### Setup Dataset

Download dataset dari SNAP dan letakkan di folder yang sama dengan notebook:

```
https://snap.stanford.edu/data/amazon0505.txt.gz
```

### Jalankan Notebook

Buka `Analisis_Jejaring_Produk_Amazon_Co_Purchase_Network_ajs.ipynb` di Google Colab atau Jupyter Notebook.

Untuk Google Colab: upload dataset ke Google Drive lalu sesuaikan `DATASET_PATH` di cell load dataset.

---

## Struktur File

```
.
├── Analisis_Jejaring_Produk_Amazon_Co_Purchase_Network_ajs.ipynb
└── README.md
```

Output yang dihasilkan notebook (disimpan di folder yang sama):

```
degree_distribution.png
centrality_analysis.png
louvain_summary.png
community_louvain.png
community_comparison.png
ic_diffusion.png
robustness_analysis.png
```

---

## Keterbatasan

- Betweenness centrality diaproksimasi (k=200, subgraf 50K node) karena full-graph OOM
- Girvan-Newman tidak konvergen pada dense subgraf BFS dari hub node (temuan empiris valid)
- Simulasi IC bersifat hipotetis karena dataset tidak memiliki timestamp transaksi
- Komunitas tidak dapat diinterpretasi secara semantik karena absensi metadata produk

---

## Referensi

- J. Leskovec dan A. Krevl, "SNAP Datasets: Stanford Large Network Dataset Collection," 2014. http://snap.stanford.edu/data
- V. D. Blondel et al., "Fast unfolding of communities in large networks," JSTAT, 2008.
- M. Girvan dan M. E. J. Newman, "Community structure in social and biological networks," PNAS, 2002.
- U. Brandes, "A faster algorithm for betweenness centrality," Journal of Mathematical Sociology, 2001.
