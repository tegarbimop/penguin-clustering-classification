# Penguins Dataset — Clustering & Classification (Dicoding BMLP)

Proyek akhir kelas **Belajar Machine Learning untuk Pemula (BMLP)** di Dicoding menggunakan dataset `penguins.csv` (Palmer Penguins).

## Ringkasan Alur
1. **Clustering (`[Clustering]_Submission_Akhir_BMLP_Tegar-Bimo-Prakoso-Putra-Ngabei.ipynb`)**
   - Pembersihan data (*missing values* & duplikat), *Label Encoding*, dan *StandardScaler*.
   - Penentuan jumlah cluster optimal dengan **Elbow Method (`KElbowVisualizer`)** → **4 cluster**.
   - Pemodelan **K-Means**, ekspor model ke `model_clustering.h5`, serta ekspor hasil cluster ke `data_clustering.csv`.
2. **Klasifikasi (`[Klasifikasi]_Submission_Akhir_BMLP_Tegar-Bimo-Prakoso-Putra-Ngabei.ipynb`)**
   - Menggunakan `data_clustering.csv` dengan pembagian data `train_test_split` (80:20).
   - Pemodelan **Decision Tree Classifier** (akurasi **1.00** pada data uji).
   - Ekspor model ke `decision_tree_model.h5`.

## Isi Folder `BMLP_Tegar-Bimo-Prakoso-Putra-Ngabei`
- `[Clustering]_Submission_Akhir_BMLP_Tegar-Bimo-Prakoso-Putra-Ngabei.ipynb`
- `[Klasifikasi]_Submission_Akhir_BMLP_Tegar-Bimo-Prakoso-Putra-Ngabei.ipynb`
- `data_clustering.csv`
- `model_clustering.h5`
- `decision_tree_model.h5`
