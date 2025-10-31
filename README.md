# Medical Recommendation API

## Deskripsi Proyek

Medical Recommendation API adalah sistem triage rumah sakit berbasis AI yang menggunakan FastAPI sebagai backend dan Google Gemini AI untuk memberikan rekomendasi departemen spesialis berdasarkan gejala pasien. Sistem ini terdiri dari backend API dan frontend sederhana untuk input data pasien.

Proyek ini dirancang untuk membantu proses triage awal di rumah sakit dengan menganalisis gejala pasien dan merekomendasikan departemen yang tepat, seperti Neurology, Cardiology, dll.

## Fitur Utama

- **Input Data Pasien**: Gender, usia, dan daftar gejala.
- **Rekomendasi AI**: Menggunakan Google Gemini AI untuk analisis gejala dan rekomendasi departemen.
- **Fallback Mode**: Jika API key Gemini tidak tersedia, menggunakan logika sederhana sebagai fallback.
- **Penyimpanan Data**: Data pasien disimpan dalam format JSON.
- **Frontend Sederhana**: Interface web untuk input dan tampilan hasil.
- **CORS Support**: Mendukung akses dari frontend lokal.

## Prerequisites

- Python 3.8 atau lebih baru
- Virtual environment (venv)
- API key Google Gemini (opsional, untuk mode AI penuh)

## Instalasi

1. **Clone atau download proyek ini** ke direktori lokal Anda.

2. **Buat virtual environment**:
   ```
   python -m venv venv
   ```

3. **Aktifkan virtual environment**:
   - Windows: `venv\Scripts\activate`
   - Linux/Mac: `source venv/bin/activate`

4. **Install dependencies**:
   ```
   pip install -r requirements.txt
   ```

5. **Konfigurasi API Key (Opsional)**:
   - Buat file `backend/.env` jika belum ada.
   - Tambahkan API key Gemini:
     ```
     GEMINI_API_KEY=your_api_key_here
     ```
   - Jika tidak ada API key, sistem akan menggunakan fallback mode.

## Penggunaan

### Menjalankan Backend

1. Pastikan virtual environment aktif.
2. Jalankan server FastAPI:
   ```
   uvicorn backend.main:app --reload
   ```
3. Server akan berjalan di `http://127.0.0.1:8000`.

### Menggunakan Frontend

1. Buka file `frontend/index.html` di browser (misalnya dengan Live Server di VSCode).
2. Isi form: Gender, Age, Symptoms (pisahkan dengan koma).
3. Klik Submit untuk mendapatkan rekomendasi departemen.

### Menguji API

- **GET /**: Cek status API.
  ```
  curl http://127.0.0.1:8000/
  ```

- **POST /recommend**: Kirim data pasien untuk rekomendasi.
  ```
  curl -X POST "http://127.0.0.1:8000/recommend" \
       -H "Content-Type: application/json" \
       -d '{"gender": "male", "age": 30, "symptoms": ["pusing", "mual"]}'
  ```

## API Endpoints

### GET /
- **Deskripsi**: Endpoint root untuk memeriksa status API.
- **Response**: `{"message": "Hospital Triage API running with Gemini integration!"}`

### POST /recommend
- **Deskripsi**: Mengirim data pasien dan mendapatkan rekomendasi departemen.
- **Request Body**:
  ```json
  {
    "gender": "male" | "female",
    "age": number,
    "symptoms": ["string", "string", ...]
  }
  ```
- **Response**:
  ```json
  {
    "recommended_department": "Neurology"
  }
  ```
- **Side Effect**: Data pasien disimpan ke `backend/data/patient_data.json`.

## Struktur Proyek

```
medical_recommend_api/
├── backend/
│   ├── main.py          # Kode utama FastAPI
│   ├── .env             # Environment variables (API key)
│   └── data/
│       └── patient_data.json  # Penyimpanan data pasien
├── frontend/
│   └── index.html       # Interface web sederhana
├── requirements.txt     # Dependencies Python
└── README.md            # Dokumentasi ini
```

## Teknologi yang Digunakan

- **Backend**: FastAPI, Uvicorn
- **AI**: Google Generative AI (Gemini)
- **Frontend**: HTML, CSS, JavaScript (vanilla)
- **Data Storage**: JSON file
- **Environment**: python-dotenv

## Troubleshooting

- **Import Error**: Pastikan dependencies terinstall dengan `pip install -r requirements.txt` di virtual environment.
- **Server Tidak Berjalan**: Gunakan `uvicorn backend.main:app --reload` untuk menjalankan server.
- **CORS Error**: Pastikan frontend mengakses `http://127.0.0.1:8000` dan CORS sudah dikonfigurasi.
- **Gemini Tidak Berfungsi**: Periksa API key di `.env`. Jika kosong, fallback mode akan digunakan.
- **Data Tidak Tersimpan**: Pastikan direktori `backend/data/` ada dan writable.

## Kontak

Jika ada pertanyaan atau masalah hubungi +6282252734105
