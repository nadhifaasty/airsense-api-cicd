# AirSense PM2.5 Category API

Praktikum Pertemuan 11: Azure Functions HTTP API untuk mengelompokkan nilai PM2.5, disertai pengujian otomatis dan GitHub Actions CI.

## Endpoint

```text
GET /api/kategori?pm25=60
```

Contoh hasil:

```json
{"pm25": 60.0, "kategori": "tidak sehat"}
```

Kategori yang digunakan: `baik`, `sedang`, `tidak sehat`, dan `sangat tidak sehat`. Nilai negatif dan parameter yang tidak diberikan menghasilkan HTTP 400.

## Menjalankan lokal

1. Gunakan Python 3.11 dan Azure Functions Core Tools v4.
2. Buat virtual environment, lalu pasang dependensi:

   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt pytest ruff
   ```

3. Jalankan tes dan pemeriksaan gaya:

   ```powershell
   python -m pytest -v
   ruff check .
   ```

4. Jalankan Function lokal dan buka `http://localhost:7071/api/kategori?pm25=60`:

   ```powershell
   func host start --port 7071
   ```

## CI

Workflow `.github/workflows/ci.yml` berjalan pada push ke `main`, pull request, dan dapat dijalankan manual. Workflow memasang dependensi, menjalankan Ruff, lalu menjalankan enam tes pytest. Run yang hijau berarti seluruh pemeriksaan tersebut lulus. Untuk bukti run merah yang diminta tugas, jalankan workflow manual dengan `demo_fail` aktif; step terakhir memang sengaja gagal dan diberi label demo. Jalankan sekali lagi dengan pilihan default untuk memperoleh run hijau.

## Deploy

Kode ini dapat diterbitkan ke Azure Functions Python 3.11. Untuk deployment, siapkan Function App dan konfigurasi deployment secara terpisah. Jangan commit `local.settings.json`, connection string, token, atau kredensial Azure.

## Struktur

```text
.
├── .github/workflows/ci.yml
├── aqi.py
├── function_app.py
├── host.json
├── requirements.txt
└── test/test_aqi.py
```
