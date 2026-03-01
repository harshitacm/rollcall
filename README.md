# RollCall – Smart QR Attendance System

RollCall is a smart attendance management system that uses **time-bound QR codes**
to mark student attendance securely and efficiently.

## 🚀 Features
- Faculty generates **QR code valid for 2 minutes**
- Students scan QR to mark attendance
- Prevents duplicate attendance
- Automatically expires QR after time limit
- Attendance stored securely in MongoDB
- Simple and clean UI

## 🛠 Tech Stack
**Frontend**
- HTML
- CSS
- JavaScript
- QRCode.js
- html5-qrcode
**Backend**
- Node.js
- Express.js
- MongoDB (Mongoose)
## ⚙️ How It Works
1. Faculty logs in and clicks **Generate QR**
2. Backend creates a **unique token** with expiry time
3. QR code is displayed to students
4. Student scans QR using camera
5. Backend validates:
   - QR is valid
   - QR is not expired
   - Student has not already marked attendance
6. Attendance is saved in database
## ⏱ QR Expiry Logic
- Each QR is valid for **2 minutes**
- Expired QR cannot be reused
- Prevents proxy attendance
## 📂 Project Structure
rollcall/
│
├── index.html # Main UI
├── test-qr.html # QR testing page
├── backend/
│ ├── server.js # Express server
│ ├── package.json
│ └── package-lock.json
└── .gitignore


---

## ▶️ How to Run Locally

### Backend
```bash
cd backend
npm install
node server.js
http://localhost:5000
