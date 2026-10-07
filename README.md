# Face'Clock – Facial Recognition Attendance System

A team project from the **National Engineering School of Sousse (ENISo)**: an attendance system that **recognizes people's faces from a camera** and automatically records who is present, with a mobile app to review accepted and rejected entries.

## ✨ Features

- **Face recognition** from a live camera feed (OpenCV + `face_recognition`)
- **Automatic attendance logging** with timestamps in MongoDB
- **Mobile app** to browse recognized persons, the **pass list** and the **reject list**, with filters
- **Sign-in / sign-up** for app users

## 🏗️ Architecture

```
Camera ──▶ Python recognition service (Flask, OpenCV) ──▶ MongoDB
                                                            ▲
Mobile app (React Native / Expo) ──REST──▶ Node.js API (Express, Mongoose)
```

| Component | Folder | Stack |
|---|---|---|
| Recognition service | `python code/` | Python, Flask, OpenCV, face_recognition, PyMongo |
| API | `backend/` | Node.js, Express, Mongoose, MongoDB |
| Mobile app | `frontend/expo-camera/` | React Native, Expo, Tailwind |

## 🚀 Getting started

**1. Recognition service**
```bash
cd "python code"
pip install flask flask-cors opencv-python face_recognition pymongo
# put one photo per known person in a "persons/" folder (file name = person's name)
python main.py
```

**2. API**
```bash
cd backend
npm install
# set your MongoDB connection URIs in index.js
npm run dev
```

**3. Mobile app**
```bash
cd frontend/expo-camera
npm install
npx expo start
```

> Sample photos in `frontend/expo-camera/persons/` are placeholders — replace them with your own images.
