# GestureXSound

Aplikasi web interaktif berbasis AI yang mengubah gerakan tangan menjadi suara secara real-time. Menggunakan **TensorFlow.js** dan model dari **Teachable Machine** untuk mendeteksi gesture spesifik melalui webcam.

## Cara Kerja Gesture
Aplikasi ini akan memicu suara tertentu saat kamera mendeteksi gerakan berikut:

| Gesture Tangan | Hasil Suara |
| :--- | :--- |
| **Metal** (🤟) | `happy.mp3` |
| **Bentuk C** (🌛) | `new.mp3` |
| **Pistol / Telunjuk Kiri** (👈) | `year.mp3` |
| **Angka Lima / Telapak** (✋) | `semuanya.mp3` |

## Fitur Utama
- **Real-time Detection**: Klasifikasi gerakan tangan instan.
- **Visual Confidence Bar**: Indikator akurasi deteksi model AI.
- **Audio Feedback**: Suara otomatis terpicu dengan sistem *cooldown* agar tidak tumpang tindih.
- **Shortcut Keyboard**: 
    - `Space`: Start/Stop sistem.
    - `1-4`: Test suara manual.
    - `T`: Test semua suara berurutan.

## Persiapan
Cukup buka file `index.html` di browser. Pastikan file suara berikut berada dalam satu folder yang sama:
- `happy.mp3`
- `new.mp3`
- `year.mp3`
- `semuanya.mp3`
