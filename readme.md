# 🍽️ Dirty Table Detection System (YOLOv8)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF) ![Task](https://img.shields.io/badge/Task-Object%20Detection-orange) ![License](https://img.shields.io/badge/License-MIT-green)

Repositori ini berisi implementasi sistem **Object Detection** untuk mendeteksi status kebersihan dan okupansi meja pada kafe atau restoran secara otomatis berbasis pemrosesan citra dan Computer Vision.

Sistem ini dikembangkan menggunakan **YOLOv8** untuk mendeteksi 3 kategori utama: meja bersih (`clean_table`), meja kotor yang perlu dibersihkan (`dirty_table`), dan meja yang sedang terisi pelanggan (`occupied_table`).

---

## 📌 Link & Sumber Daya Utama

* **Repositori GitHub:** [cahyoilahi31/Dirty-Table-Detection-](https://github.com/cahyoilahi31/Dirty-Table-Detection-)
* **📁 Dokumentasi Pengujian (Google Drive):** [Folder Dokumentasi Pengujian Deteksi Meja](https://drive.google.com/drive/folders/1h6oJoPzmLqRuIQDoUb5S0Q9aFmeWfWnu?usp=drive_link) *(Berisi video/foto hasil testing, log inferensi, dan rekaman pengujian real-time)*

---

## 🏷️ Klasifikasi & Label Dataset

Model dilatih untuk mengenali 3 objek/kondisi meja:

| ID Class | Label Class | Deskripsi |
| :---: | :--- | :--- |
| `0` | `clean_table` | Meja bersih tanpa sisa makanan/alat makan, siap digunakan pelanggan baru. |
| `1` | `dirty_table` | Meja yang berisi piring, gelas kotor, atau sisa makanan yang membutuhkan pembersihan. |
| `2` | `occupied_table` | Meja yang sedang aktif digunakan oleh pelanggan. |

---

## 📂 Struktur Repositori & Dataset

Dataset ini disusun mengikut standar folder **YOLOv8 Object Detection**:

```text
Dirty-Table-Detection/
├── dataset/
│   ├── images/
│   │   ├── train/          # Gambar data latih
│   │   ├── val/            # Gambar data validasi
│   │   └── test/           # Gambar data pengujian
│   └── labels/
│       ├── train/          # File anotasi .txt (train)
│       ├── val/            # File anotasi .txt (val)
│       └── test/           # File anotasi .txt (test)
├── data.yaml               # File konfigurasi dataset YOLO
├── train.py                # Script pelatihan model
├── detect.py               # Script pengujian / inferensi
├── requirements.txt        # Daftar pustaka Python yang dibutuhkan
└── README.md               # Dokumentasi proyek
```

### Konfigurasi `data.yaml`

```yaml
path: ./dataset
train: images/train
val: images/val
test: images/test

nc: 3
names:
  0: clean_table
  1: dirty_table
  2: occupied_table
```

---

## 🚀 Panduan Penggunaan

### 1. Persiapan Lingkungan (Setup)

Kloning repositori dan pasang dependensi yang diperlukan:

```bash
# Clone repositori
git clone https://github.com/cahyoilahi31/Dirty-Table-Detection-.git
cd Dirty-Table-Detection-

# Install Ultralytics & library pendukung
pip install -r requirements.txt
# atau langsung jalankan:
pip install ultralytics opencv-python matplotlib
```

### 2. Pelatihan Model (Training)

Untuk melatih model YOLOv8 dari awal atau menggunakan pre-trained weights (`yolov8n.pt`):

```bash
# Menggunakan CLI Ultralytics
yolo detect train data=data.yaml model=yolov8n.pt epochs=100 imgsz=640 batch=16
```

Atau jalankan via Python Script (`train.py`):

```python
from ultralytics import YOLO

# Load pre-trained model
model = YOLO('yolov8n.pt')

# Training model
results = model.train(
    data='data.yaml',
    epochs=100,
    imgsz=640,
    batch=16,
    name='dirty_table_detection_run'
)
```

### 3. Pengujian & Inferensi (Inference)

Untuk melakukan pengujian deteksi pada gambar atau sampel video baru:

**Menggunakan CLI:**

```bash
yolo detect predict model=runs/detect/dirty_table_detection_run/weights/best.pt source='path/to/test_image.jpg' conf=0.5
```

**Menggunakan Python (`detect.py`):**

```python
import cv2
from ultralytics import YOLO

# Load model terlatih
model = YOLO('runs/detect/dirty_table_detection_run/weights/best.pt')

# Inferensi pada file gambar atau video
results = model.predict(source='path/to/test_video.mp4', show=True, conf=0.5)
```

---

## 📊 Hasil Pengujian & Media

Dokumentasi lengkap mengenai pengujian lapangan dan pengujian video real-time telah diunggah ke Google Drive.

* 📽️ **Video Pengujian:** [Buka Dokumentasi Pengujian di Google Drive](https://drive.google.com/drive/folders/1h6oJoPzmLqRuIQDoUb5S0Q9aFmeWfWnu?usp=drive_link)
* 📈 **Metrik Evaluasi:** [Buka Dokumentasi Pengujian di Google Drive]([https://drive.google.com/drive/folders/1h6oJoPzmLqRuIQDoUb5S0Q9aFmeWfWnu?usp=drive_link](https://drive.google.com/drive/folders/1urF4oyCxXyDEEX1cxIrSVGR_vGEEMedQ?usp=drive_link))

---

## 🛠️ Alat Pelabelan & Augmentasi Data

* **Alat Anotasi:** Roboflow / LabelImg / CVAT
* **Preprocessing:** Resizing gambar ke 640x640 piksel dan penyesuaian orientasi.
* **Augmentasi:** Random Flip, Rotation, penyesuaian Brightness/Contrast untuk mengantisipasi pencahayaan ruangan restoran yang bervariasi.

---

## 📄 Lisensi & Kontribusi

Proyek ini dipublikasikan secara terbuka di bawah lisensi MIT. Jika Anda ingin berkontribusi (misalnya menambah variasi dataset atau mengoptimalkan akurasi model), silakan buat *Pull Request* atau buka *Issue*.

**Penulis:** [@cahyoilahi31](https://github.com/cahyoilahi31)
