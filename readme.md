# Dirty Table Detection System (YOLOv8)

Repositori ini berisi dataset dan implementasi model **Object Detection** untuk mendeteksi status kebersihan dan okupansi meja di lingkungan restoran atau kafe. Proyek ini dikembangkan untuk membantu otomatisasi pemantauan kebersihan meja secara real-time.

---

## 📌 Ringkasan Dataset & Proyek

* **Kasus Penggunaan:** Deteksi Keadaan Meja (Bersih, Kotor, Terisi)
* **Model / Framework:** Ultralytics YOLOv8
* **Format Anotasi:** YOLO (`.txt`)
* **Pembagian Data (Data Split):**
  * `train/`: Data latih
  * `val/`: Data validasi
  * `test/`: Data pengujian

---

## 🏷️ Daftar Kelas (Classes)

Model ini dirancang untuk mendeteksi 3 status utama meja:

| ID Class | Nama Kelas | Deskripsi |
| :---: | :--- | :--- |
| `0` | `clean_table` | Meja dalam kondisi bersih dan siap digunakan pengguna baru |
| `1` | `dirty_table` | Meja yang berisi sisa makanan/piring kotor dan perlu dibersihkan |
| `2` | `occupied_table` | Meja yang sedang digunakan oleh pelanggan |

---

## 📁 Struktur Direktori Repositori

```text
Dirty-Table-Detection/
├── dataset/
│   ├── images/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── labels/
│       ├── train/
│       ├── val/
│       └── test/
├── data.yaml              # File konfigurasi dataset untuk YOLOv8
├── train.py               # Script untuk pelatihan model
├── detect.py              # Script untuk inferensi / pengujian gambar & video
├── requirements.txt       # Dependencies / pustaka yang dibutuhkan
└── README.md              # Dokumentasi proyek
```

---

## ⚙️ Konfigurasi Dataset (`data.yaml`)

Pastikan konfigurasi path pada `data.yaml` sudah sesuai sebelum memulai pelatihan:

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

### 1. Persiapan Lingkungan (Setup Environment)

Clone repositori ini dan install dependensi yang diperlukan:

```bash
git clone https://github.com/cahyoilahi31/Dirty-Table-Detection-.git
cd Dirty-Table-Detection-
pip install -r requirements.txt
```

### 2. Pelatihan Model (Training)

Untuk melatih model YOLOv8 pada dataset ini:

```bash
yolo detect train data=data.yaml model=yolov8n.pt epochs=50 imgsz=640
```

### 3. Pengujian / Inferensi (Inference)

Jalankan deteksi pada gambar atau video baru:

```bash
yolo detect predict model=runs/detect/train/weights/best.pt source='path/to/your/image.jpg'
```

---

## 📊 Alat Anotasi & Pengolahan Data

* **Alat Anotasi:** Roboflow / CVAT / LabelImg
* **Preprocessing:** Resize gambar ke `640x640` pixels, normalisasi orientasi.
* **Augmentasi Data:** Auto-orient, Crop, Horizontal Flip, serta penyesuaian kecerahan untuk menangani kondisi pencahayaan restoran yang bervariasi.

---

## 📄 Lisensi & Kontribusi

Dataset dan repositori ini dibuat untuk tujuan penelitian dan pengembangan open-source. Jika Anda ingin berkontribusi, silakan lakukan *pull request* atau buka *issue* di repositori ini.

**Penulis:** [cahyoilahi31](https://github.com/cahyoilahi31)