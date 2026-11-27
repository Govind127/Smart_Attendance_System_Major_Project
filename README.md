# 🎓 Smart AI Attendance System using Face Recognition

An AI-powered Smart Attendance System built using Flask, OpenCV, and Face Recognition that automates attendance management for educational institutions. The system provides secure role-based access for Admin, Faculty, and Students, enabling real-time facial recognition attendance with interactive analytics and AI-generated insights.

## 📌 Features

### 👨‍💼 Admin
- Secure Login
- Dashboard with Analytics
- View Attendance Records
- AI Attendance Insights
- Attendance Statistics
- Top Attendance Ranking
- Daily Attendance Reports

### 👨‍🏫 Faculty
- Faculty Login
- Face Registration
- Live Camera Feed
- Start Attendance Session
- Automatic Attendance Marking

### 👨‍🎓 Student
- Student Login
- Face Registration
- View Attendance History
- Attendance Summary

## 🤖 AI Features
- Real-Time Face Recognition
- Automatic Face Detection
- Face Encoding
- Attendance Automation
- Interactive Dashboard
- AI Attendance Insights
- Proxy Attendance Reduction

## 📊 Dashboard
The dashboard includes:
- 📈 Attendance Percentage
- 👥 Total Students
- ✅ Total Attendance
- 📅 Today's Attendance
- 🏆 Top Attendees
- 📊 Interactive Charts
- 🤖 AI Generated Insights

## 🛠️ Technologies Used
- Python
- Flask
- OpenCV
- Face Recognition
- Mediapipe
- NumPy
- Pandas
- Plotly
- SQLite
- HTML
- CSS
- JavaScript

## 📂 Project Structure
```text
Smart-AI-Attendance-System
│
├── app.py
├── register.py
├── requirements.txt
├── students.db
│
├── dataset/
├── attendance/
├── modules/
├── templates/
├── static/
│
└── README.md
```

## ⚙️ Installation

### Clone Repository
```bash
git clone [https://github.com/PatilAtharva14/Smart_Attendance-System.git](https://github.com/PatilAtharva14/Smart_Attendance-System.git)
cd Smart-Attendance-System
```

### Create Virtual Environment

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Run the Application
```bash
python app.py
```

Open your browser and visit:
`http://127.0.0.1:5000`

## 📸 Face Registration
The system allows users to register their faces by:
- Capturing images using webcam
- Saving multiple face samples
- Building face encodings for accurate recognition

## 🔄 System Workflow
```text
Login
   │
   ▼
Register Face
   │
   ▼
Start Camera
   │
   ▼
Detect Face
   │
   ▼
Recognize Face
   │
   ▼
Mark Attendance
   │
   ▼
Update Database
   │
   ▼
Dashboard Analytics
```

## 📈 Attendance Analytics
The system provides:
- Attendance Percentage
- Student Attendance Records
- Faculty Attendance
- Top Attendees
- Daily Reports
- Interactive Graphs
- AI Insights

## 🔒 Security Features
- Role-Based Authentication
- Session Management
- Face Verification
- Duplicate Attendance Prevention
- Secure Login System

## 🚀 Future Enhancements
- Liveness Detection
- Anti-Proxy Detection
- Email Notifications
- SMS Alerts
- Cloud Database
- Mobile Application
- QR Attendance Backup
- Face Mask Recognition
- Multi-Camera Support
- Attendance Export (Excel/PDF)

## 📷 Screenshots
- Login Page
- Live Attendance
- Analytics Dashboard

## 🤝 Contributing
Contributions are welcome!

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature-name
   ```
3. Commit changes
   ```bash
   git commit -m "Add new feature"
   ```
4. Push to GitHub
   ```bash
   git push origin feature-name
   ```
5. Create a Pull Request

## 📄 License
This project is licensed under the MIT License.

## 👨‍💻 Collaborated With My Friend and Co-Author
**Atharva Santosh Patil**  
Final Year B.Sc. Data Science Honours

## ⭐ Support
If you found this project useful, please consider giving it a ⭐ on GitHub.  
It helps others discover the project and motivates future development!
