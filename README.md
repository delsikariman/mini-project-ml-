# Mini Project Machine Learning: Prediksi Keselamatan Penumpang Titanic

Repositori ini berisi proyek praktikum *Machine Learning* untuk membangun, melatih, menyimpan, dan men-deploy model klasifikasi prediksi keselamatan penumpang Titanic menggunakan **Python** dan **Streamlit**.

## 📁 Struktur Repositori

* `Praktikum_12_Framework_ML_Python.ipynb` — *Jupyter Notebook* berisi tahapan eksplorasi data, pra-pemrosesan, pelatihan model, dan evaluasi.
* `model_titanic.joblib` — Model *machine learning* yang telah dilatih dan disimpan dalam format `.joblib`.
* `app_streamlit.py` — Skrip aplikasi web interaktif berbasis Streamlit untuk melakukan prediksi menggunakan model yang sudah disimpan.

## 🛠️ Kebutuhan Library

Pastikan Python sudah terinstal, lalu pasang *library* berikut:

```bash
pip install streamlit scikit-learn pandas numpy joblib
