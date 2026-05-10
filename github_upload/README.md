# 🎵 Amazon Music Clustering

**GUVI | HCL Capstone Project**  
**Domain:** Music Analytics / Unsupervised Machine Learning  
**Author:** Suriya  

---

## 📌 Problem Statement

With millions of songs available on platforms like Amazon, manually categorizing tracks into genres is impractical. The goal of this project is to automatically group similar songs based on their audio characteristics using clustering techniques. By analyzing patterns in features such as tempo, energy, danceability, and more, this project develops a model that organizes songs into meaningful clusters — potentially representing different musical genres or moods — without any prior labels.

---

## 🗂️ Project Structure

```
amazon-music-clustering/
├── amazon_music_clustering.ipynb   ← Main notebook (run this)
├── final_clustered_dataset.csv     ← Output dataset with cluster labels
├── requirements.txt                ← Python dependencies
├── README.md                       ← Project documentation
└── plots/
    ├── 01_feature_distributions.png
    ├── 02_elbow_silhouette.png
    ├── 03_kmeans_pca_scatter.png
    ├── 04_dbscan_pca_scatter.png
    ├── 05_cluster_feature_barchart.png
    ├── 06_cluster_heatmap.png
    ├── 07_cluster_distributions.png
    └── 08_cluster_size_balance.png
```

---

## 📦 Dataset

**File:** `single_genre_artists.csv`  
**Size:** ~95,837 tracks  

| Column | Description |
|---|---|
| `danceability` | How suitable a track is for dancing (0–1) |
| `energy` | Intensity and activity level (0–1) |
| `loudness` | Overall loudness in decibels |
| `speechiness` | Presence of spoken words (0–1) |
| `acousticness` | Confidence the track is acoustic (0–1) |
| `instrumentalness` | Predicts if a track has no vocals (0–1) |
| `liveness` | Detects presence of a live audience (0–1) |
| `valence` | Musical positiveness (0–1) |
| `tempo` | Estimated tempo in BPM |
| `duration_ms` | Track duration in milliseconds |

> Text fields (`track_id`, `track_name`, `artist_name`) are used for reference only and dropped before clustering.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | Clustering, scaling, PCA, metrics |
| Matplotlib & Seaborn | Visualizations |

---

## 🚀 How to Run

### Option 1 — Google Colab (Recommended)
1. Open [colab.research.google.com](https://colab.research.google.com)
2. `File → Upload notebook` → select `amazon_music_clustering.ipynb`
3. Run **Cell 1** → upload `single_genre_artists.csv` when prompted
4. Run **Cell 2** → libraries install and runtime restarts automatically
5. Re-upload CSV → `Runtime → Run all`
6. Final cell downloads all results as a zip

### Option 2 — Local Jupyter
```bash
pip install -r requirements.txt
jupyter notebook amazon_music_clustering.ipynb
```
Make sure `single_genre_artists.csv` is in the same folder.

---

## 📊 Approach

### 1. Data Exploration & Preprocessing
- Loaded dataset with 95,837 tracks
- Checked for missing values (none found) and duplicates (none found)
- Dropped identifier columns: `id_songs`, `name_song`, `id_artists`, `name_artists`, `genres`, `release_date`
- Visualized distributions of all 10 audio features

### 2. Feature Selection
Selected 10 audio features that describe rhythm, mood, instrumentation, and energy:
`danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `duration_ms`

### 3. Normalization
Applied `StandardScaler` to bring all features to the same scale (mean=0, std=1). Crucial for distance-based clustering.

### 4. Dimensionality Reduction (PCA)
Reduced to 2 principal components for visualization purposes only — clustering runs on the full 10-feature matrix.

| Component | Variance Explained |
|---|---|
| PC1 | ~18% |
| PC2 | ~14% |
| Combined | ~32% |

### 5. Clustering

#### K-Means (Primary)
- Used **Elbow Method** and **Silhouette Score** to find optimal k
- Best k = **3** clusters
- Applied `KMeans(n_clusters=3, init='k-means++', n_init=10)`

#### DBSCAN (Secondary)
- Parameters: `eps=0.5`, `min_samples=15`
- Applied on PCA-reduced 15k sample, extended to full dataset via nearest-neighbour assignment
- Found **1 dense cluster** + 463 noise/outlier points (0.5%)

---

## 📈 Results

### K-Means Evaluation Metrics

| Metric | Value | Interpretation |
|---|---|---|
| Optimal k | 3 | Best cluster count by Silhouette Score |
| Silhouette Score | 0.2413 | Higher = better separation (max 1.0) |
| Davies-Bouldin Index | 1.5702 | Lower = better cluster separation |
| Inertia | 658,335 | Cluster compactness measure |

### Cluster Profiles

| Cluster | Label | Tracks | Key Characteristics |
|---|---|---|---|
| 0 | 🎤 Spoken Word / Rap | 12,513 (13.1%) | High speechiness, shorter duration |
| 1 | 🎸 Chill Acoustic | 30,807 (32.2%) | High acousticness, low energy |
| 2 | 🔊 Balanced / Mixed | 52,517 (54.8%) | High energy, high loudness |

### DBSCAN Result
DBSCAN identified **1 large dense cluster** with 463 noise/outlier tracks (0.5%). This confirms the dataset forms one contiguous density region in PCA space — K-Means is more effective for subdividing it into meaningful musical segments.

---

## 🖼️ Visualizations

| Plot | Description |
|---|---|
| `01_feature_distributions.png` | Histograms of all 10 audio features |
| `02_elbow_silhouette.png` | Elbow method + Silhouette score sweep |
| `03_kmeans_pca_scatter.png` | K-Means clusters in PCA 2D space |
| `04_dbscan_pca_scatter.png` | DBSCAN clusters in PCA 2D space |
| `05_cluster_feature_barchart.png` | Average audio features per cluster |
| `06_cluster_heatmap.png` | Feature heatmap across clusters |
| `07_cluster_distributions.png` | Feature distributions per cluster |
| `08_cluster_size_balance.png` | Cluster size distribution |

---

## 💼 Business Use Cases

- **🎧 Playlist Curation** — Automatically group songs that sound similar to enhance playlist generation
- **🔍 Song Discovery** — Suggest similar tracks to users based on their preferred audio profile
- **🎤 Artist Analysis** — Help artists and producers identify competitive songs in the same audio cluster
- **📊 Market Segmentation** — Streaming platforms can use clusters to analyze user listening patterns and optimize recommendations

---

## 📋 Evaluation Metrics Summary

| Metric | Description |
|---|---|
| Silhouette Score | Measures how similar a song is to its own cluster vs. others |
| Davies-Bouldin Index | Measures intra-cluster similarity and inter-cluster differences |
| Inertia | Measures cluster compactness (K-Means) |
| Cluster Size Balance | Evenness and distribution across clusters |
| Feature Interpretability | Clarity of dominant audio features per cluster |
