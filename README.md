# 🚀 Logo Detection with YOLO

Dự án này sử dụng [Ultralytics YOLO](https://github.com/ultralytics/ultralytics) để huấn luyện mô hình nhận diện logo từ tập dữ liệu tùy chỉnh.

---

## 📂 Cấu trúc thư mục
```
TramXeUTH/
│── .venv/              # Môi trường ảo (nên bỏ qua trong git)
│── dataset/            # Dữ liệu train/valid
│   ├── train/          
│   ├── valid/
│   └── data.yaml       # File cấu hình dataset
│── runs/               # Kết quả train (tự động sinh ra)
│── yolov8n.pt          # Pretrained YOLOv8n
│── yolo11n.pt          # Pretrained YOLO11n
│── TrainLogo.py        # File Python (tùy chỉnh)
│── requirements.txt    # Thư viện cần cài
│── .gitignore
└── README.md
```

---

## ⚙️ Cài đặt môi trường

### 1. Clone repo
```bash
git clone https://github.com/iamnubie/TramXeUTH.git
cd TramXeUTH
```
### 1.1 Download dataset (Driver)

### 2. Tạo môi trường ảo
Windows (CMD/PowerShell):
```bash
python -m venv .venv
.venv\Scripts\activate
```

Linux/MacOS:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Cài đặt thư viện
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 🏋️‍♂️ Train mô hình

### Train với YOLOv8
```bash
yolo detect train data=dataset/data.yaml model=yolov8n.pt epochs=100 imgsz=640
```

### Train với YOLO11
```bash
yolo detect train data=dataset/data.yaml model=yolo11n.pt epochs=100 imgsz=640
```

👉 Sau khi train, kết quả sẽ nằm ở:
```
runs/detect/train/
```
Model tốt nhất:  
```
runs/detect/train/weights/best.pt
```

---

## 🔍 Dự đoán (Inference)

Chạy thử dự đoán với model đã train:
```bash
yolo detect predict model=runs/detect/train/weights/best.pt source="path/to/image_or_folder"
```

Ví dụ:
```bash
yolo detect predict model=runs/detect/train/weights/best.pt source="dataset/valid/"
```

👉 Ảnh kết quả sẽ được lưu ở:
```
runs/detect/predict/
```

---

## 📌 Ghi chú
- `requirements.txt` đã được tạo từ môi trường `.venv`.
- `.gitignore` nên bỏ qua `.venv/`, `runs/`, `dataset/`, và các file `.pt` để repo gọn nhẹ.
- Nếu muốn tiếp tục train từ checkpoint trước:
```bash
yolo detect train resume model=runs/detect/train/weights/last.pt
```

---

## 📜 License
MIT License
