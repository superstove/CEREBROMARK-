
<div align="center">

# 🧠 CerebroMark
### *AI-Powered Automated Attendance System Using Face Recognition*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-black?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![dlib](https://img.shields.io/badge/dlib-Face%20Recognition-orange?style=for-the-badge)](http://dlib.net/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

<br/>

> **CerebroMark** eliminates manual attendance taking by automatically detecting and recognizing student faces from a live video feed or recorded video, marking attendance in real-time, and emailing the report — all from a clean web dashboard.

</div>

---

## 📋 Table of Contents

- [🧠 About the Project](#-about-the-project)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture & Workflow](#️-system-architecture--workflow)
- [🤖 AI Model Details](#-ai-model-details)
- [🛠️ Tech Stack](#️-tech-stack)
- [📁 Project Structure](#-project-structure)
- [⚙️ Installation & Setup](#️-installation--setup)
- [🚀 Running the Application](#-running-the-application)
- [🌐 API Endpoints](#-api-endpoints)
- [📊 Attendance Output](#-attendance-output)
- [📧 Email Integration](#-email-integration)
- [🔧 Configuration](#-configuration)
- [📌 Future Enhancements](#-future-enhancements)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🧠 About the Project

**CerebroMark** (from *Cerebro* — the mind, and *Mark* — to record) is an intelligent, fully automated attendance management system built for educational institutions. It replaces traditional roll-call methods with a seamless, computer-vision-powered pipeline.

A teacher simply opens the web dashboard, plays a class video (or connects a live webcam), clicks **Start Recognition**, and the system:

1. Detects every face in the video stream
2. Identifies each student against a pre-trained database
3. Logs their name and timestamp into a CSV file
4. Sends the completed attendance sheet directly to the teacher's email

No manual input. No missed names. No wasted class time.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🎥 **Live Video Stream** | MJPEG streaming through browser — no extra software needed |
| 🤖 **Automatic Face Recognition** | ResNet-34 based deep learning model for high accuracy |
| 📋 **Auto Attendance Logging** | Names + timestamps saved to CSV on detection |
| 🛡️ **Duplicate Prevention** | Each student marked only once per session |
| 📧 **Auto Email Report** | Attendance CSV emailed automatically at session end |
| 🖥️ **Web Dashboard** | Clean Flask-based UI to control everything from a browser |
| ⚡ **Start/Stop Control** | Toggle inference on-demand; camera runs but recognition is paused |
| 🔄 **CSV Reset** | Clear attendance before each new session with one click |

---

## 🏗️ System Architecture & Workflow

```
╔══════════════════════════════════════════════════════════════════╗
║                        CEREBROMARK WORKFLOW                      ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────┐    ║
║  │              PHASE 1: TRAINING (ONE-TIME SETUP)         │    ║
║  │                                                         │    ║
║  │   📁 Student Photos (Training_images/)                  │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   🔍 Face Detection (HOG Model)                         │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   📐 128-D Face Encoding (ResNet-34 via dlib)           │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   💾 Save Encodings → encoding_passport_size_large.pkl  │    ║
║  └─────────────────────────────────────────────────────────┘    ║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────┐    ║
║  │           PHASE 2: REAL-TIME RECOGNITION                │    ║
║  │                                                         │    ║
║  │   🎥 Video Feed (Webcam / Recorded MP4)                 │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   📉 Frame Resize to 25% (Performance Optimization)     │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   🔍 Detect Face Locations (HOG Model)                  │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   📐 Generate Face Embeddings (ResNet-34, 128-D)        │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   🔗 Compare with Known Encodings (Euclidean Distance)  │    ║
║  │            │                                            │    ║
║  │     ┌──────┴──────┐                                     ║
║  │     │             │                                     ║
║  │  ✅ MATCH       ❌ NO MATCH                              ║
║  │     │             │                                     ║
║  │     ▼             ▼                                     ║
║  │  Draw Green    Skip Frame                               ║
║  │  Bounding Box                                           ║
║  │  + Name Label                                           ║
║  │     │                                                   ║
║  │     ▼                                                   ║
║  │  📋 Mark Attendance in CSV (Name + Timestamp)           ║
║  └─────────────────────────────────────────────────────────┘    ║
║                                                                  ║
║  ┌─────────────────────────────────────────────────────────┐    ║
║  │              PHASE 3: REPORTING                         │    ║
║  │                                                         │    ║
║  │   🛑 Teacher clicks "Stop Recognition"                  │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   📊 Attendance.csv finalized                           │    ║
║  │            │                                            │    ║
║  │            ▼                                            │    ║
║  │   📧 Auto-email sent with CSV attachment                │    ║
║  └─────────────────────────────────────────────────────────┘    ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 🤖 AI Model Details

CerebroMark uses a **two-stage AI pipeline** — detection followed by recognition:

### Stage 1 — Face Detection
- **Model**: HOG (Histogram of Oriented Gradients)
- **Library**: `face_recognition` (dlib backend)
- **Purpose**: Locate all faces in the frame (bounding boxes)

### Stage 2 — Face Recognition
- **Model**: **ResNet-34 Deep Neural Network** (trained on ~3 million faces)
- **Library**: `dlib` via the `face_recognition` wrapper
- **Output**: A **128-dimensional face embedding vector** per face
- **Matching**: Euclidean distance comparison (`tolerance = 0.5`)
  - Lower distance = higher similarity
  - Threshold `0.5` balances accuracy vs false positives

```
Student Photo  →  [128-D Vector]  →  Compare Distance  →  Identify Name
                  [0.23, -0.81,        (Best Match)
                   0.44,  0.07, ...]
```

> The 128-D embedding is unique to each individual face, similar to a facial fingerprint.

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| **Language** | Python 3.8+ |
| **Web Framework** | Flask |
| **Computer Vision** | OpenCV (`cv2`) |
| **Face Recognition** | `face_recognition` library + dlib |
| **AI Model** | ResNet-34 (dlib pre-trained) |
| **Data Storage** | CSV (Attendance.csv), Pickle (.pkl encodings) |
| **Email Service** | Python `smtplib` + Gmail SMTP |
| **Frontend** | HTML/CSS/JavaScript (Jinja2 templates) |
| **Data Processing** | NumPy, Pandas |
| **Notebook** | Jupyter Notebook (experimentation) |

---

## 📁 Project Structure

```
CerebroMark/
│
├── 📂 Training_images/              # Passport-size photos of all students
│   ├── 01_Aaliya M Ismail.jpg
│   ├── 02_AAQUIB HANAN.jpg
│   └── ... (47 student photos)
│
├── 📂 iter1/                        # Development iterations / prototype versions
│   ├── app.py                       # Version 1 - basic recognition
│   ├── app1.py                      # Version 2 - improved pipeline
│   ├── app2.py                      # Version 3 - added email
│   └── app_2_vid.py                 # Version 4 - video stream support
│
├── 📂 face_recognition_models/      # dlib pre-trained model files
│
├── 📂 static/                       # Frontend static assets (CSS, JS)
│
├── 📂 templates/                    # HTML templates (Jinja2)
│   └── main.html                    # Main web dashboard
│
├── 🐍 app_2_vid.py                  # ⭐ MAIN APPLICATION (Flask + Video Stream)
├── 📓 Face_rec.ipynb                # Jupyter notebook for training & testing
├── 💾 encoding_passport_size.pkl    # Saved face encodings (small model)
├── 💾 encoding_passport_size_large.pkl  # Saved face encodings (large model) ← USED
├── 📊 Attendance.csv                # Output attendance log (auto-generated)
├── 🖼️ test_image.jpg               # Test image for validation
├── .gitignore                       # Git ignore rules
└── 📄 README.md                     # This file
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.8 or higher
- `pip` package manager
- A webcam OR a recorded `.mp4` video file
- Gmail account (for email reporting)
- Visual C++ Build Tools (Windows) — required by `dlib`

### Step 1 — Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CerebroMark.git
cd CerebroMark
```

### Step 2 — Create a Virtual Environment

```bash
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (macOS/Linux)
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
pip install flask
pip install opencv-python
pip install face_recognition
pip install numpy
pip install pandas
```

> ⚠️ **Note for Windows users**: Installing `dlib` (required by `face_recognition`) may require CMake and Visual C++ Build Tools. If you encounter errors, run:
> ```bash
> pip install cmake
> pip install dlib
> ```

### Step 4 — Add Training Images

Place each student's passport-size photo in the `Training_images/` folder.

**Naming Convention:**
```
RollNumber_StudentFullName.jpg
Example: 01_John Smith.jpg
```

### Step 5 — Generate Face Encodings

Open `Face_rec.ipynb` in Jupyter Notebook and run all cells to:
- Read all training images
- Generate face encodings
- Save to `encoding_passport_size_large.pkl`

```bash
jupyter notebook Face_rec.ipynb
```

---

## 🚀 Running the Application

### Step 1 — Configure Video Source

In `app_2_vid.py`, update the video path:

```python
# For recorded video:
video_path = r"C:\path\to\your\class_video.mp4"

# For live webcam (change to 0):
cap = cv2.VideoCapture(0)
```

### Step 2 — Configure Email

In `app_2_vid.py`, update email settings:

```python
from_email = "your_gmail@gmail.com"
password = "your_app_password"       # Gmail App Password (not your login password)
to_email = "recipient@example.com"
```

> 📌 Use a **Gmail App Password**, not your regular Gmail password. Generate one at: `Google Account → Security → 2-Step Verification → App Passwords`

### Step 3 — Start the Server

```bash
python app_2_vid.py
```

### Step 4 — Open the Dashboard

Open your browser and navigate to:
```
http://localhost:5000
```

---

## 🌐 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | `GET` | Main web dashboard |
| `/video_feed` | `GET` | Live MJPEG video stream |
| `/get_csv` | `GET` | Get current attendance CSV |
| `/clear_csv` | `POST` | Reset/clear attendance for new session |
| `/st_inf` | `POST` | **Start** face recognition inference |
| `/ed_inf` | `POST` | **Stop** recognition + auto-send email |

---

## 📊 Attendance Output

Attendance is saved to `Attendance.csv` in this format:

```csv
Name,Time
50_NEIL JOSEPH,08:31:32
28_JOFIN JOJI,10:45:50
30_JOYAL JOSE,10:45:54
08_AKSHAY S,10:46:00
04_ABHIJITH AK,10:46:03
14_ARJUN S,10:47:26
...
```

- Each student appears **only once** per session (no duplicates)
- Timestamp is automatically recorded at the moment of recognition
- CSV is reset automatically at the start of each new session

---

## 📧 Email Integration

At the end of each session (when `/ed_inf` is called):

1. 📊 The `Attendance.csv` file is finalized
2. 📧 An email is automatically sent via Gmail SMTP
3. 📎 The CSV is attached to the email
4. ✅ Teacher receives the full attendance report in their inbox

**Email Configuration Summary:**

```python
def send_email(
    subject="Attendance",
    body="Automated Attendance Report",
    to_email="teacher@school.com",
    attachment_path="Attendance.csv"
):
```

---

## 🔧 Configuration

| Parameter | Location | Default | Description |
|-----------|----------|---------|-------------|
| `tolerance` | `app_2_vid.py` line 126 | `0.5` | Face match threshold (lower = stricter) |
| `num_jitters` | `app_2_vid.py` line 123 | `2` | Encoding accuracy (higher = slower but better) |
| `model` | `app_2_vid.py` line 123 | `'large'` | `'small'` is faster, `'large'` is more accurate |
| `resize_factor` | `app_2_vid.py` line 117 | `0.25` | Frame resize for speed (0.25 = 25% of original) |
| `video_path` | `app_2_vid.py` line 161 | Your path | Path to video file or webcam index |

---

## 📌 Future Enhancements

- [ ] 🎥 Live webcam support with auto-detection
- [ ] 🗄️ Database integration (SQLite / MongoDB) for historical records
- [ ] 📱 Mobile-responsive web dashboard
- [ ] 📈 Attendance analytics dashboard with charts
- [ ] 🔔 Real-time notifications for low attendance
- [ ] 🧑‍💼 Multi-class / multi-teacher support
- [ ] ☁️ Cloud deployment (AWS / Azure / GCP)
- [ ] 🔐 Teacher login and authentication system
- [ ] 📤 Export to Excel / PDF reports
- [ ] 🌐 Integration with college ERP systems

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add some AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## 👨‍💻 Author

**CerebroMark** — Developed with the goal of modernizing classroom attendance using AI.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### ⭐ If this project helped you, please give it a star on GitHub!

*Built with ❤️ using Python, OpenCV, and dlib Face Recognition*

</div>
