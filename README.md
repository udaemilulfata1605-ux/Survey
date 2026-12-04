# 📊 Analisis Survei Kepuasan Mahasiswa terhadap Fasilitas Gedung D.1 FMIPA

Repositori ini berisi dataset dan analisis mengenai tingkat kepuasan mahasiswa terhadap fasilitas serta layanan di **Gedung D.1, Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA)**. Data dikumpulkan melalui kuesioner daring pada periode **18–20 November 2026**.

---

## 📁 Informasi Dataset

- **Nama File:** `SURVEY KEPUASAN MAHASISWA TERHADAP FASILITAS DI GEDUNG D.1 FMIPA (Jawaban) - Form Responses 1.xlsx`
- **Jumlah Responden:** 30 mahasiswa (tanpa *missing values*)
- **Skala Penilaian:** Skala Likert `1` (Sangat Tidak Puas) hingga `5` (Sangat Puas)

### Distribusi Responden berdasarkan Program Studi
| Program Studi | Jumlah Responden | Persentase |
| :--- | :---: | :---: |
| Pendidikan Matematika | 13 | 43,3% |
| Statistika dan Sains Data | 11 | 36,7% |
| Statistika Terapan dan Komputasi | 3 | 10,0% |
| Matematika | 3 | 10,0% |
| **Total** | **30** | **100%** |

---

## 🗂️ Kamus Variabel (*Data Dictionary*)

| Nama Kolom | Tipe Data | Deskripsi |
| :--- | :--- | :--- |
| `Timestamp` | Datetime | Waktu pengisian formulir survei |
| `Ruang_kelas` | Integer (1–5) | Penilaian kenyamanan dan kelayakan ruang kelas |
| `Mushola` | Integer (1–5) | Penilaian fasilitas dan kenyamanan mushola |
| `WiFi` | Integer (1–5) | Penilaian kualitas dan kestabilan koneksi internet (WiFi) |
| `Toilet` | Integer (1–5) | Penilaian kebersihan dan ketersediaan fasilitas toilet |
| `Lift` | Integer (1–5) | Penilaian operasional dan aksesibilitas lift |
| `Kebersihan_Lingkungan` | Integer (1–5) | Penilaian kebersihan area sekitar Gedung D.1 |
| `Keamanan_Kampus` | Integer (1–5) | Penilaian tingkat keamanan di lingkungan gedung |
| `Sarana_Pendukung` | Integer (1–5) | Penilaian fasilitas penunjang perkuliahan lainnya |
| `Kepuasan_Keseluruhan` | Integer (1–5) | Skor kepuasan mahasiswa secara menyeluruh |
| `Prodi` | Categorical | Program studi asal responden |

---

## 📈 Ringkasan Statistik Deskriptif

| Aspek Penilaian | Rata-rata (Mean) | Standar Deviasi | Min | Max |
| :--- | :---: | :---: | :---: | :---: |
| **Ruang Kelas** | **4,40** | 0,72 | 3 | 5 |
| **WiFi** | **3,90** | 0,80 | 3 | 5 |
| **Keamanan Kampus** | **3,90** | 0,84 | 2 | 5 |
| **Kepuasan Keseluruhan** | **3,87** | 0,68 | 3 | 5 |
| **Mushola** | **3,83** | 1,05 | 1 | 5 |
| **Toilet** | **3,80** | 0,92 | 2 | 5 |
| **Kebersihan Lingkungan** | **3,63** | 0,93 | 1 | 5 |
| **Lift** | **3,60** | 1,13 | 1 | 5 |
| **Sarana Pendukung** | **3,60** | 1,13 | 2 | 5 |

### Sorotan Utama (*Key Insights*)
- **Aspek Terbaik:** `Ruang_kelas` memperoleh nilai rata-rata tertinggi (**4,40**) dengan sebaran penilaian yang paling konsisten di antara fasilitas lainnya.
- **Area Prioritas Peningkatan:** `Lift` dan `Sarana_Pendukung` memiliki rata-rata terendah (**3,60**) sekaligus variasi penilaian yang paling lebar (*std* = 1,13), menunjukkan adanya perbedaan pengalaman yang cukup kontras antar-responden.

---
