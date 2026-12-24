# 👋 Hi, I'm Muhammad Shodiq Fathoni!

**Data Analyst | Data Scientist | Machine Learning & AI Enthusiast**  
📍 Banjar, Kalimantan Selatan, Indonesia  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-shodiq-fathoni)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shodiqfathoni3@gmail.com)
[![Portfolio Drive](https://img.shields.io/badge/Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1tZnJkQfADM4kpPbiK2QCDAhVOSGyIsFL/view?usp=drive_link)

---

## 👨‍💻 About Me

Lulusan Sarjana Kehutanan dari **Universitas Lambung Mangkurat** (IPK 3.60/4.00) dengan fokus karier di bidang **Data Science, Data Analytics, dan Machine Learning**. Berpengalaman membangun pipeline analisis data *end-to-end* mulai dari pembersihan data skala besar, *exploratory data analysis* (EDA), pemodelan prediktif & *clustering*, pengembangan sistem **Graph RAG**, hingga *deployment* aplikasi interaktif berbasis web.

---

## 🛠️ Tech Stack & Skills

* **Programming & Querying:** Python, SQL
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Machine Learning & NLP/AI:** Scikit-Learn, TensorFlow, PyCaret, LightGBM, spaCy, Graph RAG (Leiden Community Detection, RAPTOR)
* **Data Visualization & BI:** Matplotlib, Seaborn, Looker Studio, Power BI
* **Deployment & Tools:** Streamlit, Streamlit Cloud, Google Colab, Jupyter Notebook, Visual Studio Code, Git/GitHub

---

## 🚀 Featured Projects

### 1. Long-Document Summarization Pipeline berbasis Graph RAG
* **Deskripsi:** Studi kasus empiris penerapan arsitektur **Graph RAG** untuk merangkum dokumen panjang (buku non-fiksi 32 *chunks*) secara komprehensif tanpa kehilangan konteks lintas bab (*lost-in-the-middle*).
* **Highlight Teknis:**
  * Membangun pipeline ekstraksi entitas dan kanonisasi *Knowledge Graph* menggunakan **spaCy** dan **LLM** yang dikombinasikan dengan deteksi komunitas **Leiden** (*modularity score* **0.96**).
  * Mengoptimalkan seleksi konteks menggunakan skor *composite centrality*, alokasi *budget* adaptif berbasis **MMR** (*Maximal Marginal Relevance*), serta peringkasan hierarkis **RAPTOR** (kompresi 83–87%).
  * Merancang sistem evaluasi **Quality Gate** otomatis (G-Eval, *entity consistency*, dan *sentence support*) untuk memvalidasi konsistensi faktual dan mencegah halusinasi LLM.
  * link : https://zeneracourses.com/blog
* **Tech Stack:** `Python`, `spaCy`, `LLM`, `NetworkX / Leiden`, `RAPTOR`, `G-Eval`

---

### 2. Prediksi Emisi Gas Rumah Kaca (CO₂e) Sektor Pertambangan
* **Deskripsi:** Pengembangan model *machine learning* untuk memprediksi emisi gas rumah kaca ($\text{CO}_2\text{e}$) pada kegiatan operasional pertambangan guna mendukung kepatuhan regulasi dan keberlanjutan lingkungan.
* **Dampak & Solusi Bisnis:**
  * Mengestimasi proyeksi emisi di masa depan dan mendeteksi dini potensi pelampauan batas regulasi.
  * Memberikan dasar pengambilan keputusan berbasis data untuk optimasi operasional, pengadaan *Carbon Credit*, serta perencanaan lingkungan jangka panjang.
  * link : https://github.com/Shodiqfathoni/1_hackathon_project
* **Tech Stack:** `Python`, `Pandas`, `Scikit-Learn`, `Machine Learning`

---

### 3. Credit Loan Risk Prediction — Virtual Internship (ID/X Partners x Rakamin Academy)
* **Deskripsi:** Mengembangkan model klasifikasi risiko kredit menggunakan dataset Lending Club (466.285 baris, 75 kolom) untuk meminimalkan potensi kerugian gagal bayar (*charge-off* / *default*).
* **Highlight Teknis & Dampak Bisnis:**
  * Melakukan *data cleansing* menyeluruh (imputasi median/modus, penghapusan fitur *null* >40%), *feature engineering*, serta penanganan *imbalanced data* menggunakan **SMOTE** dan *Stratified K-Fold*.
  * Membandingkan beberapa algoritma dan memilih **LightGBM** dengan performa **Akurasi 99.34%** dan **AUC 0.9955**.
  * Berdasarkan simulasi data historis, model mampu mendeteksi 51.842 dari 52.186 debitur berisiko gagal bayar, yang berpotensi menyelamatkan dana sebesar **$755.908.202**.
  * Melakukan *deployment* prototipe aplikasi prediksi ke **Streamlit Community Cloud**.
  * link : https://github.com/Shodiqfathoni/id-x-Partners-data-scientist-credit-risk-project-/blob/main/idx_partners.ipynb
* **Tech Stack:** `Python`, `PyCaret`, `LightGBM`, `Pandas`, `Matplotlib`, `Streamlit`

---

### 4. Employee Attrition Classification Model — Dicoding Academy
* **Deskripsi:** Model prediksi untuk mengidentifikasi karyawan yang berpotensi keluar (*attrition*) sehingga tim HR dapat melakukan langkah retensi secara proaktif.
* **Highlight Teknis:**
  * Membersihkan dan memproses 1.500+ data karyawan serta melakukan analisis statistik untuk menemukan faktor utama *turnover*.
  * Membangun model klasifikasi dengan tingkat **akurasi 91%**.
  * Membuat visualisasi interaktif di **Looker Studio** dan aplikasi prediksi berbasis **Streamlit Cloud**.
  * link : https://github.com/Shodiqfathoni/clasification-project-pertama-expert-dicoding-data-scientist
* **Tech Stack:** `Python`, `Pandas`, `Scikit-Learn`, `Looker Studio`, `Streamlit`

---

### 5. Customer Segmentation (Clustering) for Used Car Sales
* **Deskripsi:** Analisis segmentasi pelanggan menggunakan algoritma *unsupervised learning* pada 3.500+ data penjualan mobil bekas berdasarkan preferensi kendaraan, harga, dan distribusi geografis.
* **Highlight Teknis:**
  * Menyelesaikan 100% *missing values* dan melakukan normalisasi fitur numerik.
  * Mengoptimalkan model **K-Means Clustering** menjadi 3 segmen pelanggan utama dengan **Silhouette Score 82%**.
  * Menyajikan profil klaster (pembeli merek premium, opsi ramah anggaran, dan kendaraan jarak tempuh rendah) melalui dashboard **Power BI**.
  * link : https://github.com/Shodiqfathoni/Clustering-project-IDcamp-beginner
* **Tech Stack:** `Python`, `Scikit-Learn`, `K-Means`, `Seaborn`, `Power BI`

---

## 📜 Certifications & Credentials

> 💡 **Panduan Upload Gambar Sertifikat:**  
> Buat folder bernama `assets/certificates/` di repositori GitHub Anda, lalu unggah file gambar sertifikat (`.png` atau `.jpg`) sesuai nama file di bawah ini agar gambar langsung tampil otomatis!

| Program / Sertifikasi | Penerbit | ID Kredensial & Tanggal | Preview Sertifikat |
| :--- | :--- | :--- | :---: |
| **IDCamp 2023: Data Scientist (Intermediate)** | Dicoding x Indosat Ooredoo Hutchison | `IDCAMP2023/L1-DS-113` <br> *(27 Maret 2024)* | ![IDCamp 2023](assets/certificates/sertifikat-idcamp-2023.png) |
| **Project-Based Internship: Data Scientist** | ID/X Partners x Rakamin Academy | `241067IAPMGII3062024` <br> *(Juni – Juli 2024)* | ![IDX Partners](assets/certificates/sertifikat-idx-partners.png) |
| **Belajar Penerapan Data Science** | Dicoding Indonesia | [`07Z60WK2YZQR`](https://www.dicoding.com/certificates/07Z60WK2YZQR) <br> *(19 Mei 2024)* | ![Penerapan DS](assets/certificates/sertifikat-penerapan-ds.png) |
| **Belajar Pengembangan Machine Learning** | Dicoding Indonesia | [`53XEYO37VPRN`](https://www.dicoding.com/certificates/53XEYO37VPRN) <br> *(06 Januari 2024)* | ![Pengembangan ML](assets/certificates/sertifikat-pengembangan-ml.png) |
| **Belajar Dasar Visualisasi Data** | Dicoding Indonesia | [`53XEYWQYKPRN`](https://www.dicoding.com/certificates/53XEYWQYKPRN) <br> *(06 Desember 2023)* | ![Visualisasi Data](assets/certificates/sertifikat-visualisasi-data.png) |
| **Belajar Analisis Data dengan Python** | Dicoding Indonesia | [`2VX36LMMQXYQ`](https://www.dicoding.com/certificates/2VX36LMMQXYQ) <br> *(19 Oktober 2023)* | ![Analisis Data Python](assets/certificates/sertifikat-analisis-python.png) |
| **Belajar Dasar Structured Query Language (SQL)** | Dicoding Indonesia | [`L4PQ810K4ZO1`](https://www.dicoding.com/certificates/L4PQ810K4ZO1) <br> *(29 September 2023)* | ![Dasar SQL](assets/certificates/sertifikat-dasar-sql.png) |

---

## 🎓 Education & Organization

* **Universitas Lambung Mangkurat** — *S1 Kehutanan (IPK 3.60/4.00)* | Aug 2019 – Feb 2024  
  * *Skripsi:* Analysis of Cultivation Methods and Business Feasibility of Kelulut Honey (*Trigona sp.*) at the Sakatalu Berkarya Forest Farmer Group.
* **FOMITEK (Forum of Interest in Forest Product Technology)** — *Committee & Coordinator* | Sep 2023 – May 2024

---

## 📫 Let's Connect!

Tertarik berkolaborasi atau berdiskusi seputar **Data Analytics, Data Science, atau AI**? Silakan hubungi saya melalui:
* **Email:** [shodiqfathoni3@gmail.com](mailto:shodiqfathoni3@gmail.com)
* **LinkedIn:** [linkedin.com/in/muhammad-shodiq-fathoni](https://www.linkedin.com/in/muhammad-shodiq-fathoni)
* **WhatsApp / Phone:** +62 822-5222-7087
