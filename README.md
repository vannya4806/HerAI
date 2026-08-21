# HerAI

Aplikasi macOS untuk mendeteksi kelelahan pelajar saat belajar menggunakan laptop, lewat webcam secara real-time. Ketika sistem mendeteksi tanda-tanda kelelahan, karakter interaktif di layar akan memberi respons (kata-kata semangat atau mematikan layar) untuk mengingatkan pengguna beristirahat.

## Latar Belakang

Proyek ini merupakan bagian dari tema **Kesehatan x Pendidikan**, dengan fokus pada deteksi kelelahan (fatigue detection) menggunakan computer vision. Alih-alih hanya menampilkan notifikasi biasa, HerAI menggunakan pendekatan interaktif lewat karakter yang bereaksi terhadap kondisi pengguna.

## Alur Sistem

```
Webcam (CameraService)
   -> Deteksi wajah & landmark (FatigueDetectionService)
      -> Klasifikasi kondisi: lelah / tidak lelah (FatigueState)
         -> Reaksi karakter (CharacterViewModel -> CharacterView)
            -> Output: kata-kata semangat, atau layar dimatikan jika lelah berat
```

## Struktur Proyek

```
HerAI/
├── HerAI/
│   ├── Model/
│   │   └── FatigueState.swift            # enum kondisi: alert / lowVigilant / drowsy
│   ├── Services/
│   │   ├── CameraService.swift           # capture webcam via AVFoundation
│   │   └── FatigueDetectionService.swift # deteksi landmark & klasifikasi kelelahan
│   ├── View/
│   │   ├── CameraControllerView.swift    # tampilan live camera preview
│   │   ├── CharacterView.swift           # tampilan karakter interaktif
│   │   └── StartMenuView.swift           # halaman awal aplikasi
│   ├── ViewModel/
│   │   ├── CameraControllerViewModel.swift
│   │   ├── CharacterViewModel.swift
│   │   └── StartMenuViewModel.swift
│   ├── Assets.xcassets
│   ├── ContentView.swift
│   └── HerAIApp.swift
└── ml-training/                          # pipeline training model (terpisah dari Xcode project)
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    ├── preprocess.py
    ├── train.py
    └── export_to_coreml.py
```

## Tech Stack

- **SwiftUI** — UI aplikasi (karakter, animasi, navigasi antar screen)
- **AVFoundation** — capture feed webcam
- **Vision framework** — deteksi facial landmark
- **Core ML** — menjalankan model hasil training (dikonversi dari Python)
- **Python** (training pipeline terpisah) — preprocessing data, training model, konversi ke Core ML

## Dataset

Model dilatih menggunakan kombinasi:
- **Fatigue Dataset** (Kaggle) — dataset gambar wajah dengan label fatigue
- **UTA-RLDD** — dataset akademik (University of Texas at Arlington), video real-life drowsiness dengan label alert / low vigilant / drowsy

## Setup & Menjalankan Proyek

### Prasyarat
- macOS dengan Xcode terinstal
- Webcam (built-in atau external)

### Langkah
1. Clone repository ini
2. Buka `HerAI.xcodeproj` di Xcode
3. Pastikan target **HerAI** memiliki key **Privacy - Camera Usage Description** di tab **Info** (Signing & Capabilities target)
4. Jika menggunakan App Sandbox, pastikan **Hardware > Camera** dicentang di tab **Signing & Capabilities**
5. Build & Run (Cmd+R)
6. Berikan izin akses kamera saat diminta oleh sistem

### Training Model (opsional, untuk development)
Pipeline training model ada di folder `ml-training/`, terpisah dari project Xcode:
1. Siapkan dataset di `ml-training/data/raw/`
2. Jalankan `preprocess.py` untuk ekstraksi frame/wajah
3. Jalankan `train.py` untuk fine-tuning model
4. Jalankan `export_to_coreml.py` untuk mengonversi model ke format `.mlmodel`
5. Pindahkan file `.mlmodel` hasil export ke folder `Model/` di project Xcode

## Status

🚧 Dalam pengembangan.

## Kontributor

- (tambahkan nama/anggota tim di sini)
