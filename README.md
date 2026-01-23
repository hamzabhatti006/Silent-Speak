# 🤟 Silent Speak

A full-stack web application for learning **American Sign Language (ASL)** with AI-powered camera evaluation. Built with React + TypeScript + Vite for the frontend and Flask + Python for the backend.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?logo=flask)

---

## ✨ Features

- 🎓 **Progressive Learning Levels** - Beginner, Intermediate, Pro, and Advanced tiers
- 📸 **AI Camera Evaluation** - Real-time sign language recognition using MediaPipe
- 🏆 **Leaderboards** - Compete with other learners
- 📊 **Progress Tracking** - Track your learning journey
- ✉️ **Email Verification** - Secure signup process

---

## 📋 Prerequisites

Before you begin, install the following:

| Tool | Version | Download |
|------|---------|----------|
| **Node.js** | v16 or higher | [nodejs.org](https://nodejs.org/) |
| **Python** | v3.8 or higher | [python.org](https://www.python.org/) |
| **MySQL** | v8.0 or higher | [dev.mysql.com](https://dev.mysql.com/downloads/mysql/) |
| **Git** | Latest | [git-scm.com](https://git-scm.com/) |

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/aboudyattia/Silent-Speak.git
cd Silent-Speak
```

### 2. Set Up the Database

Start MySQL and create the database:

```bash
# Option A: Run the SQL script directly
mysql -u root -p < backend/silent_speak_createDB.sql

# Option B: Manually create the database
mysql -u root -p
```

If using Option B, run these SQL commands:

```sql
CREATE DATABASE IF NOT EXISTS silentspeak_test;
USE silentspeak_test;

-- Users table
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    email_verified BOOLEAN DEFAULT FALSE,
    email_verification_code VARCHAR(10),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- User progress table
CREATE TABLE user_progress (
    user_id INT PRIMARY KEY,
    level_type VARCHAR(100) NOT NULL DEFAULT 'beginner',
    level_number INT NOT NULL DEFAULT 1,
    streak INT NOT NULL DEFAULT 0,
    last_activity DATE NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    CONSTRAINT fk_user_progress_user
      FOREIGN KEY (user_id) REFERENCES users(id)
      ON DELETE CASCADE
);
```

### 3. Configure Database Credentials

Update your MySQL password in **all 4 files** in `backend/credentials/`:

| File | What to Update |
|------|----------------|
| `login.py` | `DB_CONFIG["password"]` |
| `signup.py` | `DB_CONFIG["password"]` + Email settings |
| `user_progress.py` | `DB_CONFIG["password"]` |
| `verify_email.py` | `DB_CONFIG["password"]` |

Example configuration:

```python
DB_CONFIG = {
    "host": "localhost",
    "user": "root",
    "password": "your_actual_mysql_password",  # ← Change this!
    "database": "silentspeak_test",
    "port": 3306
}
```

### 4. Configure Email (Optional)

For email verification to work, update `backend/credentials/signup.py`:

```python
SMTP_EMAIL = "your_email@gmail.com"      # Your Gmail address
SMTP_PASSWORD = "your_app_password"       # Gmail App Password
SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 587
```

> **Note:** For Gmail, enable 2FA and create an [App Password](https://support.google.com/accounts/answer/185833). If you skip this, signup works but emails won't send.

### 5. Install Dependencies

```bash
# Frontend dependencies
npm install

# Backend dependencies
cd backend
pip3 install -r requirements.txt
cd ..
```

### 6. Start the Application

You need **two terminal windows**:

**Terminal 1 - Backend (Flask):**
```bash
cd backend
python3 app.py
```
> Backend runs on `http://localhost:5001`

**Terminal 2 - Frontend (Vite):**
```bash
npm run dev
```
> Frontend runs on `http://localhost:5173`

### 7. Open the App

Navigate to **http://localhost:5173** in your browser 🎉

---

## 📁 Project Structure

```
HackTheBias/
├── backend/                    # Python Flask backend
│   ├── credentials/            # Database & email config
│   │   ├── login.py           # Login logic + DB config
│   │   ├── signup.py          # Signup + email config
│   │   ├── user_progress.py   # Progress tracking + DB config
│   │   └── verify_email.py    # Email verification + DB config
│   ├── app.py                 # Main Flask application
│   ├── ai_evaluation.py       # AI sign detection
│   ├── requirements.txt       # Python dependencies
│   ├── silent_speak_createDB.sql  # Database schema
│   └── add_level_scores_table.sql # Leaderboard table
├── src/                       # React TypeScript frontend
│   ├── App.tsx               # Main app component
│   ├── Home.tsx              # Home page
│   ├── LoginPage.tsx         # Login
│   ├── SignupPage.tsx        # Signup
│   ├── Beginner.tsx          # Beginner levels
│   ├── BeginnerLevels.tsx    # Level selection
│   ├── CameraQuizPage.tsx    # Camera-based quiz
│   └── *.css                 # Stylesheets
├── public/                    # Static assets (A-Z images)
├── package.json              # Node.js dependencies
├── vite.config.ts            # Vite configuration
└── README.md                 # You are here!
```

---

## 🔧 Configuration Reference

### Database Config (`backend/credentials/*.py`)

```python
DB_CONFIG = {
    "host": "localhost",        # MySQL host
    "user": "root",             # MySQL username
    "password": "your_password", # MySQL password
    "database": "silentspeak_test",  # Database name
    "port": 3306                # MySQL port (default: 3306)
}
```

### Email Config (`backend/credentials/signup.py`)

```python
SMTP_EMAIL = "your_email@gmail.com"
SMTP_PASSWORD = "your_app_password"  # NOT your Gmail password
SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 587
```

---

## 🐛 Troubleshooting

### Database Connection Errors

**Error:** `Access denied for user 'root'@'localhost'`

```bash
# Verify MySQL is running
mysql.server start          # macOS
sudo service mysql start    # Linux

# Test your credentials
mysql -u root -p
```

### Port Already in Use

**Error:** `Port 5001 is already in use`

```bash
# Find and kill process on port 5001
lsof -ti:5001
kill -9 $(lsof -ti:5001)
```

### Backend Not Connecting

**Error:** `Network error` or `Failed to fetch` on signup/login

1. **Check backend is running** - Terminal should show `Running on http://0.0.0.0:5001`
2. **Test backend manually:**
   ```bash
   curl http://localhost:5001/
   # Should return: {"status":"SilentSpeak backend running"}
   ```
3. **Ensure both servers are running** - You need 2 terminals open

### Camera Not Working

- Use `localhost` (not `127.0.0.1`)
- Grant camera permissions when prompted
- Use Chrome or Firefox (Safari may have issues)

### Missing Dependencies

```bash
# Python
cd backend && pip3 install -r requirements.txt

# Node
npm install
```

---

## 🧪 Testing the Setup

1. **Test Backend Health:**
   ```bash
   curl http://localhost:5001/
   ```

2. **Create a Test Account:**
   - Navigate to http://localhost:5173
   - Click "Sign Up"
   - Fill in the form
   - Check email for verification code (if email configured)

3. **Test Camera Features:**
   - Login and navigate to Pro or Advanced levels
   - Allow camera access when prompted

---

## 👥 Contributors

- [@al1ina](https://github.com/al1ina) - Alina
- [@aboudyattia](https://github.com/aboudyattia) - Abdelrahman Attia
- [@AbiyaR2](https://github.com/AbiyaR2)
- [@hamzabhatti006](https://github.com/hamzabhatti006)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Happy Learning! 🤟**
