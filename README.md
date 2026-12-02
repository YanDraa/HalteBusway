<div align="center">

# 🚌 Analisis Geospasial & Zonasi Halte Busway Transjakarta (DKI Jakarta)
### *Geospatial Data Mining, Commercial Catchment Analysis, Haversine Distance & Agglomerative Clustering*

[![Python](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-1.2.0-139C5A?style=for-the-badge&logo=pandas&logoColor=white)](https://geopandas.org/en/stable/docs/reference.html)
[![Shapely](https://img.shields.io/badge/Shapely-2.2.0-2A9D8F?style=for-the-badge)](https://shapely.readthedocs.io/en/stable/geometry.html)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Agglomerative-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Folium](https://img.shields.io/badge/Folium-OpenStreetMap-77B829?style=for-the-badge&logo=leaflet&logoColor=white)](https://python-visualization.github.io/folium/)

[![Interactive Map Portal](https://img.shields.io/badge/🗺️_Interactive_Maps-GitHub_Pages-2a9d8f?style=for-the-badge)](https://yandraa.github.io/HalteBusway/)
[![View Notebook](https://img.shields.io/badge/📓_Notebook-nbviewer-orange?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/YanDraa/HalteBusway/blob/main/Soal%20Halte%20Busway%20-%20Geospatial%20Data%20Mining.ipynb)

</div>

---

> **Ringkasan Bilingual (*Bilingual Executive Overview*)**  
> **🇮🇩 Bahasa Indonesia:** Proyek *Geospatial Data Mining* ini menganalisis **99 titik pemberhentian Transjakarta** (**60 Halte** dan **39 Bus Stop**) di 5 kota administrasi Daerah Khusus Jakarta menggunakan **GeoPandas**, **Shapely**, **scikit-learn**, **Matplotlib**, dan **Folium (OpenStreetMap)**. Analisis mencakup peta *choropleth* kependudukan 2023, *overlay* sebaran halte, seleksi **39 halte target minimarket** (`Out == 1`) beserta zona *buffer* radius **500 meter**, matriks jarak **Haversine** (`99 × 99`), serta zonasi wilayah dengan **Agglomerative Clustering** (`k = 4` dan `k = 6`).  
> **🇬🇧 English Summary:** This geospatial data mining project analyzes **99 Transjakarta stops** (**60 BRT Shelters / Halte** and **39 Bus Stops**) across Jakarta's five administrative municipalities. It combines vector geometry transformations (`EPSG:4326` & `EPSG:32748` UTM Zone 48S), 2023 population choropleth mapping, 500 m commercial catchment buffering (`14.58%` overlap reduction), pairwise Haversine distance analysis (farthest pair: `34.02 km`), and average-linkage Agglomerative Clustering (`k = 4` and `k = 6`), complete with 7 interactive OpenStreetMap web maps.

---

## 📑 Daftar Isi (*Table of Contents*)

- [🗺️ Portal Peta Interaktif (*Interactive Map Portal*)](#️-portal-peta-interaktif-interactive-map-portal)
- [🏗️ Arsitektur Alur Kerja (*Workflow Architecture*)](#️-arsitektur-alur-kerja-workflow-architecture)
- [📂 Struktur Repositori & Dataset (*Repository & Dataset*)](#-struktur-repositori--dataset-repository--dataset)
- [🔬 Metodologi & Hasil Temuan (*Methodology & Key Findings*)](#-metodologi--hasil-temuan-methodology--key-findings)
  - [Fase 1 — Load & Transformasi Data Geospasial (`1a`–`1b`)](#fase-1--load--transformasi-data-geospasial-1a1b)
  - [Fase 2 — Visualisasi Kependudukan & Overlay Halte (`2a`–`2b`)](#fase-2--visualisasi-kependudukan--overlay-halte-2a2b)
  - [Fase 3 — Analisis Target Minimarket & Buffer 500 Meter (`3a`–`3b`)](#fase-3--analisis-target-minimarket--buffer-500-meter-3a3b)
  - [Fase 4 — Matriks Jarak Haversine & Rute Terjauh (`4a`–`4c`)](#fase-4--matriks-jarak-haversine--rute-terjauh-4a4c)
  - [Fase 5 — Zonasi Wilayah Agglomerative Clustering (`5a`–`5f`)](#fase-5--zonasi-wilayah-agglomerative-clustering-5a5f)
- [⚙️ Panduan Menjalankan & Deploy GitHub Pages (*Setup & Deployment*)](#️-panduan-menjalankan--deploy-github-pages-setup--deployment)
- [🧠 Catatan Teknis & *Engineering Pitfalls*](#-catatan-teknis--engineering-pitfalls)

---

## 🗺️ Portal Peta Interaktif (*Interactive Map Portal*)

Seluruh **7 peta interaktif** (`Folium` + `OpenStreetMap`, bebas API key) telah diekspor sebagai halaman web mandiri di folder [`docs/`](docs/) lengkap dengan portal utama [`docs/index.html`](docs/index.html) agar dapat dijelajahi langsung melalui **GitHub Pages**:

| No | Fase | Peta Interaktif (*Interactive Map*) | Fitur Interaktif (*LayerControl & Tooltip*) | Live Link (GitHub Pages) | Berkas Lokal |
| :-: | :-: | :--- | :--- | :---: | :--- |
| 🗺️ | **Hub** | **Portal Semua Peta (Viewer Terpadu)** | Sidebar navigasi 7 peta dalam satu tampilan | [Buka Portal](https://yandraa.github.io/HalteBusway/) | [`docs/index.html`](docs/index.html) |
| 1 | `2a` | **Choropleth Penduduk DKI Jakarta (2023)** | Gradasi `YlOrRd` + tooltip kota & jiwa | [Live Map](https://yandraa.github.io/HalteBusway/01_choropleth_penduduk_2023.html) | [`01_choropleth_penduduk_2023.html`](docs/01_choropleth_penduduk_2023.html) |
| 2 | `2b` | **Overlay 99 Halte & Bus Stop** | Layer terpisah `Halte (60)` & `Bus Stop (39)` | [Live Map](https://yandraa.github.io/HalteBusway/02_overlay_halte_bus_stop.html) | [`02_overlay_halte_bus_stop.html`](docs/02_overlay_halte_bus_stop.html) |
| 3 | `3a` | **Target 39 Halte Minimarket (`Out = 1`)** | Toggle layer target vs 60 titik non-target | [Live Map](https://yandraa.github.io/HalteBusway/03_target_minimarket_halte_out.html) | [`03_target_minimarket_halte_out.html`](docs/03_target_minimarket_halte_out.html) |
| 4 | `3b` | **Zona Buffer Radius 500 Meter** | Bandingkan layer `0.0045° EPSG:4326` vs `UTM EPSG:32748` | [Live Map](https://yandraa.github.io/HalteBusway/04_buffer_500m_minimarket.html) | [`04_buffer_500m_minimarket.html`](docs/04_buffer_500m_minimarket.html) |
| 5 | `4c` | **Garis Jarak Haversine Terjauh (`34.02 km`)** | `LineString` & marker `Fresh Market PIK` → `Cibubur Junction` | [Live Map](https://yandraa.github.io/HalteBusway/05_rute_haversine_terjauh.html) | [`05_rute_haversine_terjauh.html`](docs/05_rute_haversine_terjauh.html) |
| 6 | `5b` | **Zonasi Agglomerative Clustering (`k = 4`)** | 4 layer cluster toggleable + atribut lengkap | [Live Map](https://yandraa.github.io/HalteBusway/06_clustering_k4_haversine.html) | [`06_clustering_k4_haversine.html`](docs/06_clustering_k4_haversine.html) |
| 7 | `5e` | **Zonasi Agglomerative Clustering (`k = 6`)** | 6 layer cluster toggleable + perbandingan zonasi | [Live Map](https://yandraa.github.io/HalteBusway/07_clustering_k6_haversine.html) | [`07_clustering_k6_haversine.html`](docs/07_clustering_k6_haversine.html) |

> 💡 **Catatan:** Agar tautan `Live Map` di atas aktif di GitHub, aktifkan GitHub Pages satu kali pada menu **Settings → Pages → Build and deployment (`Deploy from a branch`: `main` / folder `/docs`)**.

---

## 🏗️ Arsitektur Alur Kerja (*Workflow Architecture*)

```mermaid
flowchart TD
    A["Input Data: Excel Halte (99), TopoJSON Jakarta (5), CSV Penduduk (2023)"] --> B["Fase 1: Shapely Point(Long, Lat) & GeoDataFrame (EPSG:4326)"]
    B --> C["Fase 2: Choropleth Penduduk & Visual Layering Halte vs Bus Stop"]
    B --> D["Fase 3: Filter Target Minimarket (Halte & Out==1) -> 39 Titik"]
    D --> E["Buffer 500m: Hint 0.0045° (EPSG:4326) vs Metrik UTM (EPSG:32748)"]
    B --> F["Fase 4: Matriks Jarak Haversine (99 x 99 km) & Pasangan Terjauh"]
    F --> G["Fase 5: Agglomerative Clustering (metric='precomputed', linkage='average')"]
    G --> H["Zonasi k=4 & k=6 (Tabel 11 Kolom, Peta Statis Matplotlib + Folium, Narasi)"]
    E --> I["Kesimpulan Akhir & Rekomendasi Spasial"]
    H --> I
```

---

## 📂 Struktur Repositori & Dataset (*Repository & Dataset*)

```text
HalteBusway/
├── Soal Halte Busway - Geospatial Data Mining.ipynb   # Notebook utama (1a–5f + Kesimpulan Akhir)
├── Data Lokasi Halte.xlsx                             # Dataset 99 titik halte & bus stop Transjakarta
├── jakarta-simplified-topo.json                       # Peta batas 5 kota administrasi DKI Jakarta (TopoJSON)
├── topologi.json                                      # Salinan identik (byte-for-byte) jakarta-simplified-topo.json
├── Jumlah Penduduk Jakarta 2023.csv                   # Data penduduk DKI Jakarta 2023 (delimiter ';')
├── requirements.txt                                   # Daftar dependensi Python untuk reproduksi
├── docs/                                              # Portal web & 7 peta interaktif Folium (GitHub Pages)
│   ├── index.html
│   └── 01_choropleth_penduduk_2023.html ... 07_clustering_k6_haversine.html
└── README.md                                          # Dokumentasi proyek interaktif
```

<details>
<summary><b>📊 Klik untuk melihat Skema & Audit Lengkap Dataset (<i>Click to expand Dataset Schema & Audit</i>)</b></summary>

1. **`Data Lokasi Halte.xlsx`** — `99` baris × `9` kolom (`0` *missing values*, `0` duplikat `Nama Halte`):
   | Kolom | Tipe | Deskripsi & Statistik Aktual |
   | :--- | :--- | :--- |
   | `Nama Halte` | `str` | Nama titik pemberhentian unik (`99` entri) |
   | `Rute` | `int / str` | Kode koridor/rute campuran (`1`–`13`, `'1A'`, `'BW4'`, `'D21'`; `30` nilai unik) |
   | `Tipe` | `str` | **`Halte` (60)** dan **`Bus Stop` (39)** |
   | `Lokasi` | `str` | Jakarta Selatan (`30`), Jakarta Pusat (`26`), Jakarta Barat (`22`), Jakarta Utara (`16`), Jakarta Timur (`5`) |
   | `Lat`, `Long` | `float` | Rentang `Lat`: `-6.3686` s.d. `-6.1028` \| Rentang `Long`: `106.7264` s.d. `106.8936` |
   | `In`, `Out`, `Transit` | `int (0/1)` | `In=1` (`50`), `Out=1` (`68`: 39 Halte + 29 Bus Stop), `Transit=1` (`38`: seluruhnya bertipe `Halte`) |

2. **`jakarta-simplified-topo.json`** — TopoJSON (`5` poligon kota administrasi tanpa Kepulauan Seribu, `id`, `provinsi`, `kabkot`, `geometry`). Saat dimuat via `gpd.read_file()`, `crs` awalnya bernilai `None` dan wajib di-set ke `EPSG:4326`. Validasi spasial `gpd.sjoin(..., predicate="within")` memastikan **0 titik berada di luar Jakarta** (terdapat 7 titik perbatasan dengan selisih label `Lokasi` vs poligon `kabkot` akibat penyederhanaan batas TopoJSON).

3. **`Jumlah Penduduk Jakarta 2023.csv`** — CSV berpemisah titik koma (`;`), total **10.643.577 jiwa** di 5 kota administrasi.

</details>

---

## 🔬 Metodologi & Hasil Temuan (*Methodology & Key Findings*)

### Fase 1 — Load & Transformasi Data Geospasial (`1a`–`1b`)
- Memuat dataset Excel dan mengonversi pasangan koordinat `(Long, Lat)` menggunakan `shapely.geometry.Point(lon, lat)` menjadi `GeoDataFrame` ber-CRS **`EPSG:4326`** (WGS 84).
- Seluruh **99 geometri `Point`** lolos validasi `is_valid == True` dan verifikasi urutan koordinat Kartesian `(x=Long, y=Lat)` dalam batas geografis `[106.7264, -6.3686, 106.8936, -6.1028]`.

### Fase 2 — Visualisasi Kependudukan & Overlay Halte (`2a`–`2b`)
- Menggabungkan poligon TopoJSON (`set_crs("EPSG:4326")`) dengan data penduduk 2023 (`sep=";"`), menempatkan label anotasi pada `representative_point()` berbasis UTM Zone 48S (`EPSG:32748`), dan membuat peta *choropleth* (`YlOrRd`) serta *visual layering* (`60` `Halte` vs `39` `Bus Stop`).
- **Temuan Ketimpangan Layanan vs Populasi:**

| Kota Administrasi | Penduduk (2023) | Jumlah Halte | Jumlah Bus Stop | Total Titik |
| :--- | :---: | :---: | :---: | :---: |
| **Jakarta Timur** | **3.079.618** *(tertinggi)* | 4 | 1 | **5** *(tersedikit)* |
| **Jakarta Barat** | 2.470.054 | 7 | 15 | 22 |
| **Jakarta Selatan** | 2.235.606 | 19 | 11 | **30** *(terbanyak)* |
| **Jakarta Utara** | 1.808.985 | 6 | 10 | 16 |
| **Jakarta Pusat** | **1.049.314** *(terendah)* | 24 | 2 | 26 |
| **Total (5 Kota)** | **10.643.577** | **60** | **39** | **99** |

### Fase 3 — Analisis Target Minimarket & Buffer 500 Meter (`3a`–`3b`)
- **Kriteria Target (`3a`):** Karena konsumen berbelanja saat tiba di tujuan (*tap out*) dan soal menekankan tipe **halte**, diterapkan filter `Tipe == "Halte" & Out == 1` menghasilkan **39 halte target** (`23` halte transit, `16` halte non-transit) — terkonsentrasi di **Jakarta Pusat (13)** dan **Jakarta Selatan (12)**.
- **Analisis Zona Penyangga 500 m (`3b`):** Mengimplementasikan `buffer(0.0045)` pada `EPSG:4326` (sesuai hint) sekaligus membandingkannya secara kuantitatif dengan *best practice* proyeksi metrik **UTM Zone 48S (`EPSG:32748`)** `buffer(500)`:
  - Rata-rata luas per halte (`0.0045°` EPSG:4326): **`777.524,2 m²`**
  - Rata-rata luas per halte (`500 m` UTM 48S): **`784.137,1 m²`** (rasio `0.9916`, selisih hanya **`0,84%`**)
  - Total luas kotor 39 zona: **`30,32 km²`** → luas cakupan unik gabungan setelah *overlap*: **`25,90 km²`** (UTM: `26,09 km²`), menunjukkan **reduksi *overlap* `14,58%`** akibat padatnya jarak antar halte di koridor Sudirman–Thamrin.

### Fase 4 — Matriks Jarak Haversine & Rute Terjauh (`4a`–`4c`)
- Mengimplementasikan fungsi `haversine_distance()` berbasis `sklearn.metrics.pairwise.haversine_distances` dengan konversi `[Lat, Long]` ke radian (`np.radians`) dan jari-jari bumi $R = 6371.0\text{ km}$.
- **Statistik Matriks Jarak (`99 × 99`, segitiga atas):**
  - Minimum: **`0,0036 km`** (`3,6 m`, `Tosari <-> Tosari 2`)
  - Median: **`8,06 km`** | Rata-rata: **`8,76 km`**
  - Maksimum (**Jarak Terjauh**): **`34,02 km`** (`34.0179 km`) dari **`Fresh Market PIK`** (*Jakarta Utara*, `In=1, Out=0`) menuju **`Cibubur Junction`** (*Jakarta Timur*, `In=1, Out=1`).

<details>
<summary><b>🏆 Klik untuk melihat Top-5 Pasangan Halte dengan Jarak Haversine Terjauh (<i>Top-5 Farthest Pairs</i>)</b></summary>

| Peringkat | Keberangkatan (`In = 1`) | Lokasi Asal | Tujuan (`Out = 1`) | Lokasi Tujuan | Jarak (km) |
| :-: | :--- | :--- | :--- | :--- | :---: |
| 1 | **Fresh Market PIK** | Jakarta Utara | **Cibubur Junction** | Jakarta Timur | **34.02** |
| 2 | **Cibubur Junction** | Jakarta Timur | **Buddha Tzu Chi** | Jakarta Utara | **33.66** |
| 3 | **Cibubur Junction** | Jakarta Timur | **PIK Avenue** | Jakarta Utara | **33.64** |
| 4 | **Cibubur Junction** | Jakarta Timur | **Ruko Cordoba 3** | Jakarta Utara | **33.26** |
| 5 | **Cibubur Junction** | Jakarta Timur | **RS PIK 1** | Jakarta Utara | **32.48** |

</details>

### Fase 5 — Zonasi Wilayah Agglomerative Clustering (`5a`–`5f`)
- Menggunakan `AgglomerativeClustering(n_clusters=k, metric="precomputed", linkage="average")` dengan input matriks jarak Haversine 99 titik penuh.
- **Perbandingan Granularitas (`k = 4` vs `k = 6`):** Menaikkan jumlah klaster dari `4` menjadi `6` memecah klaster pusat yang semula sangat besar (`57` titik) menjadi tiga zona yang lebih tajam (**Inti Pusat–Selatan 49**, **Timur Laut 5**, dan **Simpul Cawang–Cililitan 3**), sementara zona **Barat–Pesisir Utara (33)**, **Selatan Pinggiran (8)**, dan *outlier* geografis **Cibubur Junction (1)** tetap konsisten.

<details>
<summary><b>🧩 Klik untuk melihat Rincian Anggota & Cakupan Wilayah Cluster k = 4 dan k = 6 (<i>Cluster Breakdown</i>)</b></summary>

#### Konfigurasi `k = 4`
| Cluster | Jumlah | Komposisi Kota Administrasi | Koridor & Cakupan Area |
| :-: | :-: | :--- | :--- |
| **0** | **57** | Jakpus (26), Jaksel (22), Jaktim (4), Jakut (4), Jakbar (1) | Zona Inti CBD (Blok M–Sudirman–Thamrin–Monas–Harmoni–Kuningan–Salemba) + Timur/Utara dekat |
| **1** | **33** | Jakbar (21), Jakut (12) | Zona Barat–Pesisir Utara (Olimo–Kota Tua–Grogol–Jelambar–Puri Kembangan–Pluit–Ancol–PIK) |
| **2** | **8** | Jaksel (8) | Zona Selatan Pinggiran (Ragunan, Lebak Bulus, MRT Lebak Bulus, Pondok Indah 2/3, UI, Tanjung Barat) |
| **3** | **1** | Jaktim (1) | *Outlier* Ujung Tenggara (`Cibubur Junction`) |

#### Konfigurasi `k = 6`
| Cluster | Jumlah | Komposisi Kota Administrasi | Koridor & Cakupan Area |
| :-: | :-: | :--- | :--- |
| **0** | **33** | Jakbar (21), Jakut (12) | Tetap: Zona Barat–Pesisir Utara |
| **1** | **5** | Jakut (4), Jaktim (1) | **Baru:** Zona Timur Laut (`Pulomas`, `Pemuda Rawamangun`, `Kemayoran Landas Pacu Timur`, `JIS`, `Sunter Boulevard Barat`) |
| **2** | **8** | Jaksel (8) | Tetap: Zona Selatan Pinggiran |
| **3** | **1** | Jaktim (1) | Tetap: *Outlier* Ujung Tenggara (`Cibubur Junction`) |
| **4** | **49** | Jakpus (26), Jaksel (22), Jakbar (1) | Inti Pusat–Selatan (poros CBD Blok M–Senayan–Sudirman–Thamrin–Monas–Kuningan–Manggarai) |
| **5** | **3** | Jaktim (3) | **Baru:** Zona Simpul Timur-Selatan (`Cawang Sentral`, `PGC`, `Cililitan`) |

</details>

---

## ⚙️ Panduan Menjalankan & Deploy GitHub Pages (*Setup & Deployment*)

### 1. Menjalankan Secara Lokal (*Local Reproduction*)

```bash
# 1. Clone repositori
git clone https://github.com/YanDraa/HalteBusway.git
cd HalteBusway

# 2. (Opsional) Buat virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate

# 3. Instal seluruh dependensi
pip install -r requirements.txt

# 4. Buka dan jalankan notebook
jupyter notebook "Soal Halte Busway - Geospatial Data Mining.ipynb"
```

### 2. Mengaktifkan Peta Interaktif di GitHub Pages
1. Pastikan seluruh folder `docs/` dan `README.md` sudah di-*push* ke branch `main`.
2. Buka repositori di GitHub → **Settings** → **Pages**.
3. Pada **Build and deployment**, pilih **Source: `Deploy from a branch`**, lalu pilih branch **`main`** dan folder **`/docs`**, kemudian klik **Save**.
4. Dalam 1–2 menit, portal peta interaktif akan aktif di **`https://yandraa.github.io/HalteBusway/`**.

---

## 🧠 Catatan Teknis & *Engineering Pitfalls*

<details>
<summary><b>🛠️ Klik untuk melihat Pelajaran Teknis Selama Pengembangan (<i>Technical Notes</i>)</b></summary>

1. **TopoJSON `crs=None`:** `geopandas.read_file("jakarta-simplified-topo.json")` memuat geometri tanpa CRS (`None`), sehingga wajib memanggil `.set_crs("EPSG:4326")` sebelum operasi spasial.
2. **Urutan Koordinat `Point(Long, Lat)` vs Haversine `[Lat, Long]`:** Shapely/GeoPandas menggunakan urutan Kartesian `(x=Long, y=Lat)`, sedangkan `sklearn.metrics.pairwise.haversine_distances` mewajibkan **`[Lat, Long]`** dalam satuan **radian**.
3. **`AgglomerativeClustering` di `scikit-learn >= 1.4`:** Parameter `affinity` sudah dihapus dan `metric="haversine"` melempar `ValueError`; gunakan **`metric="precomputed"`** dengan input matriks jarak Haversine.
4. **Basemap Tanpa API Key:** `tiles="OpenStreetMap"` dipilih untuk seluruh peta interaktif Folium karena bebas biaya, bebas *billing*, dan aman dipublikasikan tanpa mengekspos API key pihak ketiga (menghindari *watermark* `API Key Required` dari server *tile* berbayar).
5. **Duplikat Berkas & Delimiter CSV:** `topologi.json` merupakan salinan identik dari `jakarta-simplified-topo.json`, sedangkan `Jumlah Penduduk Jakarta 2023.csv` menggunakan pemisah titik koma (`sep=";"`).

</details>

---

<div align="center">

*Disusun oleh **Andra (`YanDraa`)** — Tugas Geospatial Data Mining (Busway Transjakarta, Daerah Khusus Jakarta)*

</div>

