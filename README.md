# 🎓 Student Registration Form (Firebase + HTML + CSS + JavaScript)

## 📘 Project Overview
This project is a **Student Registration Form** built using **HTML, CSS, and JavaScript** with **Firebase Firestore** integration.  
It allows users to **register students**, automatically **store their data in Firebase**, and **display registered students in real time** using Firestore’s live updates.

---

## 🚀 Features
✅ Beautiful responsive form with background image and modern UI  
✅ Real-time database connectivity using **Firebase Firestore**  
✅ Live updates — newly registered students appear instantly in the table  
✅ Validation to ensure all fields are filled  
✅ Uses ES6 modules for clean Firebase integration  

---

## 🧩 Technologies Used
| Technology | Purpose |
|-------------|----------|
| **HTML5** | Structure of the form and data table |
| **CSS3** | Styling and layout (modern, responsive design) |
| **JavaScript (ES6)** | Form handling and Firebase operations |
| **Firebase Firestore** | Cloud database for storing student information |

---

## 📁 Project Structure
Student-Registration-Form/
│
├── Student.webp # Background image
├── index.html # Main application file
└── README.md # Project documentation

pgsql
Copy code

---

## ⚙️ Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new Firebase project (or use an existing one)
3. Navigate to **Firestore Database → Create Database**
4. Go to **Project Settings → General → Your apps → SDK setup and configuration**
5. Copy the Firebase config object and paste it inside the JavaScript section of `index.html`:
   ```js
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT_ID.appspot.com",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
Enable Firestore and read/write permissions for testing (use Firebase rules).

---

## 💻 How to Run
Clone or download this repository

bash
Copy code
git clone (https://karanprajapati15.github.io/Student-Registration-Form/)
Open the folder and launch index.html in your browser

Fill in the form and click Register

Your data will appear below in the Registered Students Table
---

## 🧠 Learning Outcomes
Understanding of Firebase Firestore integration

Real-time data retrieval using onSnapshot()

Frontend form validation and user feedback

Clean, responsive UI design
---

## 🪄 Example Output
Form Preview:

A stylish, blurred glass-like registration form

Displays all student data dynamically below

Table Example:

Name	Age	Email	Course
John Doe	21	john@example.com	BCA

---

## 🧑‍💻 Author
Karan Prajapati
Student Developer | Passionate about Web Development & Firebase Integration

---



