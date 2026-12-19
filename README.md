# Attedance-monitoring-system

## 📌 Project Overview

The **Attendance Monitoring System** is a web-based application developed to simplify and manage student attendance. It allows students to log in using their registered details, automatically track their attendance time, and earn reward points based on their attendance duration.

The system also provides a management dashboard where authorized staff can view, search, and monitor student attendance records.

## 🚀 Features

### 👨‍🎓 Student Login
- Student login using registered name and student ID.
- Trainer selection.
- Student details are validated using Firebase Realtime Database.
- Automatic navigation to the attendance timer page.

### ⏱️ Attendance Monitoring
- Automatically starts the timer after successful login.
- Displays the student's attendance duration.
- Students can manually log out using the OFF button.
- Automatic logout after 3 hours.
- Records entry time, exit time, and total attendance duration.

### ⭐ Reward Points
- Students earn reward points based on their attendance duration.
- 10 reward points are awarded for every 1 minute and 30 seconds.
- Reward points are displayed on the student page.
- Earned points are saved in Firebase.

### 🔐 Management Login
- Separate login for authorized management staff.
- Secure access to the attendance records dashboard.

### 📊 Management Dashboard
- Displays student attendance records.
- Shows student name, student ID, trainer name, entry time, exit time, time difference, date, and reward points.
- Search attendance records using student name or student ID.
- Attendance details are stored in Firebase Realtime Database.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Firebase Realtime Database
- GitHub Pages

## 🔥 Firebase Database Structure

The application uses Firebase Realtime Database to store registered student details and attendance records.

### Student Node
Stores registered student information:
- Student Name
- Student ID

### Attendance Node
Stores attendance information:
- Student Name
- Student ID
- Trainer
- Entry Time
- Exit Time
- Time Difference
- Date
- Reward Points

## ⚙️ How to Run the Project

1. Clone or download this repository.
2. Open the HTML file in a code editor.
3. Configure your Firebase Realtime Database URL.
4. Make sure the registered student details are available in Firebase.
5. Run the HTML file in a browser.
