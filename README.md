# 🎯 FaceAttend – Face Recognition Attendance System

A real-time desktop attendance system that uses **face recognition** to log employee or student check-ins and check-outs — no passwords, no cards, just your face.

---

## 📸 Screenshots

### Login – Welcome Back
![Login Screenshot](images/img2.PNG)

### Main Window
![Main Window Screenshot](images/img1.PNG)

> 📷 *Register New User screenshot coming soon*

---

## ✨ Features

- 🟢 **Login** – Recognizes your face and logs your check-in with a timestamp
- 🔴 **Logout** – Recognizes your face and logs your check-out with a timestamp
- ➕ **Register New User** – Captures your face and saves it to the local database
- 📄 **Auto Logging** – All attendance records are saved to `log.txt` in CSV format
- 🖥️ **Live Webcam Feed** – Real-time camera stream displayed in the app window

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core language |
| OpenCV (`cv2`) | Webcam capture & image processing |
| `face_recognition` | Face detection & recognition (dlib-based) |
| Tkinter | Desktop GUI |
| Pickle | Storing face embeddings locally |

---

## 📁 Project Structure

```
FaceAttend/
│
├── main.py          # Main application & GUI logic
├── util.py          # Helper functions (buttons, labels, recognition)
├── log.txt          # Auto-generated attendance log
├── db/              # Auto-created folder storing face embeddings (.pickle files)
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/tasneem123khliel/FaceAttend.git
cd FaceAttend
```

### 2. Install dependencies
```bash
pip install opencv-python face_recognition pillow
```

> ⚠️ `face_recognition` requires `dlib`. On Windows, it's recommended to install a prebuilt wheel. On Linux/Mac, run:
> ```bash
> pip install cmake dlib
> ```

### 3. Run the app
```bash
python main.py
```

---

## 📋 Log Format

Attendance is saved in `log.txt` as:
```
name, timestamp, action
```

**Example:**
```
tasneem,2026-03-28 18:15:27.549675,in
tasneem,2026-03-28 18:15:31.194527,out
```

---

## 🔮 Future Improvements

- [ ] Export attendance log to Excel or PDF
- [ ] Add a dashboard to view attendance history
- [ ] Support multiple cameras
- [ ] Email or notification alerts

---

## 🤝 Contributing

Pull requests are welcome! Feel free to open an issue for suggestions or bug reports.
