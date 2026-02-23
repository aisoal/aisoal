# AIsoal: Automated Question Generation Platform

![AIsoal Status](https://img.shields.io/badge/Status-Thesis%20Project-blue)
![Architecture](https://img.shields.io/badge/Architecture-Microservices-orange)
![LLM Support](https://img.shields.io/badge/AI-Multi%20Frontier%20Models-green)

**AIsoal** adalah platform _Automated Question Generation_ (AQG) berbasis _Large Language Models_ (LLM) yang dirancang untuk menghasilkan instrumen penilaian pendidikan secara otomatis dari materi ajar digital (PDF).

Platform ini dikembangkan sebagai bagian dari Tesis Magister Informatika dengan judul:

> _"Otomasi Pembuatan Soal Berbasis LLM: Evaluasi Komparatif Lima Frontier LLM Konteks Bahasa Indonesia"_

---

## 🌟 Fitur Utama

- **Multi-Model Support**: Mengintegrasikan 5 model frontier terkini:
  - Claude-4.5-Sonnet
  - Gemini-3.0-Pro
  - GPT-5.2
  - Grok-4.1
  - Sonar
- **Kontrol Kognitif Granular**: Mendukung level kognitif **LOTS** (C1-C2), **MOTS** (C3), dan **HOTS** (C4-C6), serta mode Campuran (_Mixed Stratified_).
- **Format Soal Beragam**: Pilihan Ganda (_Multiple Choice_), Isian Singkat, Benar/Salah, dan Esai.
- **PDF Context Aware**: Mendukung unggah materi buku teks (BSE) dengan fitur pemotongan halaman (_page slicing_) otomatis.
- **Validasi Output**: Mekanisme _Regex Extraction_ & _JSON Repair_ di backend untuk menjamin format data 100% valid.
- **Stateless AI Gateway**: Layer AI terpisah berbasis Python/FastAPI untuk estimasi token dan manajemen koneksi LLM.

---

## 🏗️ Arsitektur Sistem & Dokumentasi

Sistem ini dibangun menggunakan arsitektur **Microservices**. Silakan klik link di bawah untuk panduan instalasi dan dokumentasi teknis masing-masing layanan:

| Layanan      | Teknologi Utama              | Fungsi Utama                                     | Dokumentasi                                            |
| :----------- | :--------------------------- | :----------------------------------------------- | :----------------------------------------------------- |
| **Frontend** | React.js, Chakra-UI          | Antarmuka pengguna (UI/UX)                       | [📄 Lihat Panduan](https://github.com/aisoal/frontend) |
| **Backend**  | Node.js, Express             | Logika bisnis, Prompt Engineering, Validasi JSON | [📄 Lihat Panduan](https://github.com/aisoal/backend)  |
| **AI Layer** | Python, perplexity, tiktoken | Gateway LLM, Estimasi Token                      | [📄 Lihat Panduan](https://github.com/aisoal/ai)       |
| **Database** | MySQL                        | Penyimpanan data relasional                      | [📄 Lihat Skema](https://github.com/aisoal/database)   |

---

## 📝 Cara Penggunaan

1.  Buka browser di `http://localhost:5174`.
2.  Login menggunakan akun pengguna (default/demo account).
3.  Masuk ke menu **Generate Soal**.
4.  **Upload PDF**: Unggah file materi (misal: Buku Sejarah Kelas 12).
5.  **Konfigurasi**:
    - Pilih halaman (contoh: `10-15`).
    - Pilih Model (misal: `Gemini-3.0-Pro`).
    - Pilih Tipe Soal & Kesulitan.
6.  Klik **Generate**. Sistem akan memproses:
    - Backend mengirim teks & prompt ke AI Layer.
    - AI Layer meminta respon ke LLM.
    - Backend menerima teks mentah, membersihkan JSON, dan menyimpan ke database.
7.  Hasil soal akan muncul dalam bentuk kartu.

---

## 👨‍💻 Author & License

Proyek ini dibuat untuk tujuan penelitian akademis (Tesis).
**Copyright © 2026 Nabil Aziz Bima Anggita**

Account GitHub: [@nabilaba](https://github.com/nabilaba) | [@nabil-aba](https://github.com/nabil-aba)
