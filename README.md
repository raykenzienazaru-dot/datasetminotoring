# 🌱 AI Sensor Monitoring untuk Lingkungan Tanaman

Proyek AI dan IoT untuk mempelajari bagaimana data sensor lingkungan dapat diolah menjadi model TensorFlow Lite yang ringan untuk pengembangan perangkat embedded.

Model menggunakan **suhu**, **kelembapan udara**, dan **kelembapan tanah** untuk mengklasifikasikan kondisi lingkungan tanaman menjadi **Low**, **Moderate**, atau **High**.

> [!IMPORTANT]
> Proyek ini bersifat **edukatif, eksperimental, dan prototipe**. Hasil model tidak boleh dijadikan dasar tunggal untuk keputusan pertanian nyata, diagnosis penyakit, atau tindakan perawatan tanaman.

## 📌 Gambaran Proyek

Tujuan proyek ini adalah mempelajari alur pengembangan AI untuk sistem sensor IoT secara menyeluruh. Dataset sintetis berbasis literatur disusun secara mandiri, diproses, lalu digunakan untuk membandingkan beberapa algoritma Machine Learning. Tiny Neural Network kemudian dibuat menggunakan TensorFlow/Keras agar dapat dikonversi menjadi TensorFlow Lite.

Model INT8 final tersedia di:

```text
models/modelsensorminotoring.tflite
```

## 🔄 Alur Sistem

Sistem menggunakan dua modul sensor fisik untuk menghasilkan tiga parameter input:

- **DHT22** mengukur suhu dan kelembapan udara.
- **Sensor kelembapan tanah** membaca kondisi tanah basah atau kering, kemudian nilainya dipetakan menjadi persentase kelembapan tanah.

```mermaid
flowchart LR
    A[DHT22] --> B[Suhu °C]
    A --> C[Kelembapan Udara %]
    D[Sensor Kelembapan Tanah] --> E[Kondisi Basah atau Kering]
    B --> F[Data Sensor]
    C --> F
    E --> F
    F --> G[Validasi dan Preprocessing]
    G --> H[Normalisasi]
    H --> I[Kuantisasi INT8]
    I --> J[modelsensorminotoring.tflite]
    J --> K{Klasifikasi}
    K --> L[Low]
    K --> M[Moderate]
    K --> N[High]
    O[ESP32-CAM] -. Jalur visual terpisah .-> P[Analisis Citra Tanaman]
```

Alur inferensi model sensor:

1. DHT22 membaca suhu dan kelembapan udara.
2. Sensor tanah membaca tingkat kelembapan atau kondisi basah/kering.
3. Sistem memeriksa validitas pembacaan sensor.
4. Data disusun dalam urutan `[suhu, kelembapan udara, kelembapan tanah]`.
5. Data dinormalisasi menggunakan parameter yang sama seperti saat pelatihan.
6. Input dikonversi ke INT8 menggunakan `scale` dan `zero point` tensor TFLite.
7. Model menjalankan inferensi dan memilih kelas dengan skor tertinggi.

ESP32-CAM berada pada jalur analisis visual terpisah dan bukan input model sensor `.tflite` ini.

## 🤖 Peran Model dalam Sistem IoT

Selain sekadar membaca sensor, `modelsensorminotoring.tflite` dapat digunakan sebagai **otak pendukung pengambilan keputusan** dalam sistem IoT. Model mengubah kombinasi nilai suhu, kelembapan udara, dan kelembapan tanah menjadi status `Low`, `Moderate`, atau `High` yang lebih mudah dipahami dan diproses oleh komponen lain.

Hasil klasifikasi tersebut dapat dimanfaatkan untuk:

- **Monitoring otomatis** — mengubah data numerik dari DHT22 dan sensor kelembapan tanah menjadi status kondisi lingkungan yang mudah dipahami pengguna.
- **Early warning** — ketika model menghasilkan kelas `High`, dashboard dapat menampilkan peringatan bahwa kondisi lingkungan tanaman sedang tidak ideal dan perlu diperiksa.
- **Trigger tindakan** — kelas `High` dapat memicu notifikasi, pencatatan log, atau perintah kepada robot untuk melakukan pemeriksaan ulang.
- **Pendukung AI Vision** — hasil model sensor dapat digabungkan dengan hasil CNN. Contohnya, `Vision = Rust (94%)` dan `Environmental Risk = High` dapat membuat sistem memberikan prioritas pemeriksaan yang lebih tinggi.
- **Input rekomendasi** — backend atau knowledge base dapat memilih informasi dan rekomendasi berdasarkan kombinasi hasil klasifikasi visual dan kondisi lingkungan.
- **Riwayat kondisi tanaman** — hasil `Low`, `Moderate`, dan `High` dapat disimpan bersama waktu, identitas tanaman, dan lokasi untuk mengamati perubahan kondisi.
- **Dashboard analytics** — data historis dapat digunakan untuk membuat grafik, misalnya jumlah kejadian `High` pada suatu tanaman atau area selama satu minggu.
- **Prioritas patroli robot** — ketika beberapa area dipantau, robot dapat diarahkan untuk memeriksa area berstatus `High` terlebih dahulu.

```mermaid
flowchart LR
    A[Data DHT22 dan Sensor Tanah] --> B[Model TFLite]
    B --> C{Low / Moderate / High}
    C --> D[Dashboard dan Riwayat]
    C --> E[Notifikasi Early Warning]
    C --> F[Prioritas Patroli Robot]
    G[Hasil CNN dari ESP32-CAM] --> H[Backend atau Knowledge Base]
    C --> H
    H --> I[Informasi dan Rekomendasi]
```

> [!CAUTION]
> Model sebaiknya menjadi **pendukung keputusan**, bukan satu-satunya pengendali sistem. Aktuator fisik seperti pompa penyiraman harus memiliki aturan, validasi pembacaan sensor, batas aman, timeout, dan mekanisme kontrol manual yang terpisah. Prediksi `High` sebaiknya memicu pemeriksaan atau evaluasi lanjutan, bukan langsung menjalankan tindakan yang berisiko.

## 💡 Hal yang Saya Pelajari

Proyek ini memberikan pengalaman baru bagi saya mengenai:

- Pengumpulan, penyusunan, dan dokumentasi dataset
- Preprocessing data sensor
- Pembagian data train, validation, dan test
- Normalisasi data
- Pelatihan Machine Learning
- Evaluasi accuracy, precision, recall, F1-score, dan confusion matrix
- Neural network
- TensorFlow dan Keras
- Konversi model menjadi `.tflite`
- INT8 quantization
- Persiapan AI untuk perangkat IoT dan embedded

Saya belajar bahwa pengembangan AI bukan hanya tentang mendapatkan akurasi tinggi. Sumber data, asumsi, evaluasi, keterbatasan, dan kesesuaian model dengan hardware juga harus dipahami.

## 📊 Dataset

Dataset merupakan **literature-informed synthetic dataset** yang saya riset dan susun secara mandiri untuk pembelajaran dan prototipe. Dataset ini **bukan hasil unduhan dari Kaggle** dan bukan salinan dataset publik.

Referensi pertanian digunakan untuk menetapkan baseline, lalu aturan sintetis dikembangkan untuk menghasilkan **9.000 sampel seimbang**:

| Kondisi lingkungan | Jumlah sampel |
|---|---:|
| Low | 3.000 |
| Moderate | 3.000 |
| High | 3.000 |
| **Total** | **9.000** |

Data tersebut bukan observasi langsung dari lahan pertanian.

## 🎛️ Fitur Input dan Sensor

Walaupun menggunakan dua modul fisik, model menerima tiga fitur karena DHT22 menghasilkan dua pengukuran.

| Indeks | Fitur model | Sensor | Satuan | Keterangan |
|---:|---|---|---|---|
| 0 | Temperature | DHT22 | °C | Suhu udara di sekitar tanaman |
| 1 | Humidity | DHT22 | % RH | Kelembapan udara di sekitar tanaman |
| 2 | Soil Moisture | Sensor kelembapan tanah | % | Tingkat kelembapan dari kondisi kering hingga basah |

Sensor tanah perlu dikalibrasi untuk menentukan nilai referensi saat benar-benar kering dan basah. Nilai mentah kemudian dipetakan ke persentase yang konsisten dengan input model. Arah nilai ADC dapat berbeda tergantung modul, sehingga kalibrasi harus dilakukan pada perangkat yang digunakan.

Output model adalah kategori **kondisi/risiko lingkungan**, bukan identitas penyakit tanaman.

## 🧠 Arsitektur Model

```text
Input (3 fitur)
    ↓
Dense (16 unit, ReLU)
    ↓
Dense (8 unit, ReLU)
    ↓
Dense (3 unit, Softmax)
    ↓
Low / Moderate / High
```

Softmax menghasilkan skor untuk setiap kelas. Kelas dengan skor tertinggi dipilih sebagai prediksi.

## ⚙️ Proses Pelatihan

1. Menyusun dan memeriksa dataset sensor sintetis berbasis literatur.
2. Memisahkan tiga fitur input dan label target.
3. Membagi data secara stratified menjadi train, validation, dan test.
4. Melakukan normalisasi nilai sensor.
5. Membandingkan Decision Tree, Random Forest, dan Gradient Boosting.
6. Membuat Tiny Neural Network menggunakan TensorFlow/Keras.
7. Mengevaluasi model pada synthetic test set.
8. Mengonversi model Keras menjadi TensorFlow Lite.
9. Menerapkan INT8 quantization.

Preprocessing pada perangkat harus sama dengan saat pelatihan, termasuk urutan fitur dan parameter normalisasi.

## 📈 Evaluasi Model

| Model | Test Accuracy | Test Loss |
|---|---:|---:|
| Tiny Neural Network | **95,41%** | **0,1069** |

Nilai **95,41% hanya berasal dari pengujian pada synthetic dataset berbasis aturan dan literatur**. Nilai tersebut tidak dapat dianggap sebagai akurasi di lahan nyata karena data lapangan dapat memiliki noise, perbedaan kalibrasi, perubahan cuaca, variasi wilayah, dan kondisi yang tidak terwakili dalam dataset.

### Riwayat Pelatihan

| Accuracy training dan validation | Loss training dan validation |
|---|---|
| ![Kurva accuracy training dan validation](training-validation-accuracy.jpeg) | ![Kurva loss training dan validation](training-validation-loss.jpeg) |

### Evaluasi Terperinci

| Confusion matrix | Classification report |
|---|---|
| ![Confusion matrix model](confusion-matrix.jpeg) | ![Laporan precision recall dan F1-score](classification-report.jpeg) |

Seluruh diagram menunjukkan performa pada synthetic test set, bukan kondisi pertanian dunia nyata.

## 🔄 Konversi TensorFlow Lite

| Artefak | Format | Ukuran | Kegunaan |
|---|---|---:|---|
| `MODEL.keras` | Keras | 27,60 KB | Model hasil pelatihan |
| `MODEL.tflite` | Float TFLite | 3.008 bytes (2,94 KB) | Model TFLite floating-point |
| `modelsensorminotoring.tflite` | INT8 TFLite | 3.344 bytes (3,27 KB) | Model final terkuantisasi |

## 📦 INT8 Quantization

INT8 quantization merepresentasikan nilai dan operasi model menggunakan bilangan bulat 8-bit. Manfaat yang diharapkan meliputi kebutuhan memori lebih rendah, inferensi efisien pada perangkat kompatibel, dan format yang lebih sesuai untuk eksperimen embedded AI.

Ukuran INT8 yang sedikit lebih besar daripada model float dapat terjadi pada jaringan sangat kecil karena metadata kuantisasi dan overhead struktur. Sebelum digunakan, tipe data, `scale`, dan `zero point` tensor harus diperiksa dari interpreter TFLite.

## 🔎 Contoh Prediksi

```text
Pembacaan sensor:
Suhu              = 28,0 °C
Kelembapan udara  = 60,0 %
Kelembapan tanah  = 70,0 % (cenderung basah)

Urutan fitur:
[28.0, 60.0, 70.0]

Contoh skor:
Low      = 0,94
Moderate = 0,05
High     = 0,01

Prediksi: Low
```

Skor di atas hanya ilustrasi alur input/output dan bukan saran pertanian.

### Pratinjau Prediksi

![Contoh prediksi kondisi lingkungan](example-predictions.jpeg)

Nilai confidence pada gambar berasal dari contoh terkontrol dalam prototipe dan bukan kepastian untuk kondisi lapangan.

## 🗂️ Struktur Proyek

```text
AI_SENSOR/
├── dataset/
│   └── home.zip
├── dataset_disease/
│   └── archive (3).zip
├── dataset_disease1/
│   └── DATASET_SENSOR.zip
├── models/
│   ├── MODEL.keras
│   ├── MODEL.tflite
│   ├── modelsensorminotoring.tflite
│   ├── MODEL.joblib
│   └── SET.joblib
├── training-validation-accuracy.jpeg
├── training-validation-loss.jpeg
├── confusion-matrix.jpeg
├── classification-report.jpeg
├── example-predictions.jpeg
└── README.md
```

## ⚠️ Keterbatasan

- Dataset sintetis dan tidak berisi observasi lapangan nyata.
- Batas kelas merupakan asumsi rekayasa berbasis literatur, bukan ambang agronomi universal.
- Model memprediksi kondisi lingkungan, bukan penyakit tanaman.
- Kelembapan tanah tidak sama dengan kelembapan daun.
- Pembacaan basah/kering dipengaruhi kalibrasi, jenis tanah, dan modul sensor.
- Performa dapat menurun akibat noise, drift, atau perbedaan kalibrasi.
- Model belum divalidasi melalui pengujian lapangan terkontrol.
- Model tidak memberikan rekomendasi pestisida, fungisida, irigasi, atau perawatan.

## 🚀 Pengembangan Selanjutnya

- Mengumpulkan data nyata dari DHT22 dan sensor kelembapan tanah
- Mengkalibrasi nilai tanah kering dan basah
- Membandingkan data sintetis dengan data lapangan
- Melatih ulang model menggunakan data nyata
- Menguji model pada tanaman, wilayah, dan musim berbeda
- Mengukur latency, RAM, dan konsumsi daya pada hardware target
- Mengintegrasikan TFLite dengan ESP32 atau platform embedded lain
- Membangun dashboard riwayat sensor dan prediksi
- Menggabungkan konteks sensor dengan model visual yang divalidasi terpisah

## 📄 Disclaimer

Repositori ini dibuat hanya untuk **pendidikan, eksperimen, dan pengembangan prototipe**. Model dan dataset belum divalidasi untuk keputusan pertanian nyata. Penggunaan praktis memerlukan data lapangan representatif, kalibrasi sensor, validasi khusus tanaman dan lokasi, tinjauan ahli, serta pengujian menyeluruh.

## 🌟 Catatan Penutup

Proyek ini bukan hanya tentang menghasilkan sebuah file `.tflite`, tetapi merupakan bagian dari proses saya mempelajari bagaimana sebuah ide dapat berkembang dari data, eksperimen, kegagalan, evaluasi, hingga akhirnya menjadi model AI yang dapat digunakan dalam sebuah sistem nyata.

Masih banyak kekurangan dan hal yang perlu dikembangkan. Namun, saya berharap hasil pembelajaran ini dapat menjadi dasar untuk pengembangan saya berikutnya dan juga berguna sebagai referensi bagi orang lain yang sedang belajar AI, Machine Learning, IoT, dan TensorFlow Lite. 🌱
