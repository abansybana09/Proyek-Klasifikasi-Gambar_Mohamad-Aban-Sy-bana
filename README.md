# Image Classification dengan CNN - Animals-10

Proyek klasifikasi gambar menggunakan Convolutional Neural Network (CNN) untuk mengklasifikasikan gambar hewan ke dalam 10 kategori.

## Dataset
**Animals-10** dari Kaggle (~26.000 gambar)
- Kelas: butterfly, cat, chicken, cow, dog, elephant, horse, sheep, spider, squirrel
- Resolusi asli tidak seragam (tanpa preprocessing)

## Arsitektur Model
- Model Sequential dengan 4 blok Conv2D + BatchNormalization + MaxPooling2D
- Flatten + Dense(512) + Dropout(0.5) + Dense(256) + Dropout(0.3) + Dense(10, softmax)
- Optimizer: Adam
- Loss: Categorical Crossentropy

## Struktur Direktori
```
submission/
├── tfjs_model/          # Model TensorFlow.js
├── tflite/              # Model TF-Lite + label.txt
├── saved_model/         # Model SavedModel
├── notebook.ipynb       # Notebook utama
├── README.md
└── requirements.txt
```

## Cara Menjalankan
1. Install dependencies: `pip install -r requirements.txt`
2. Buka dan jalankan `notebook.ipynb`
