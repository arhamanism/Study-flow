# 📚 StudyFlow — Smart Study Planner

StudyFlow is a desktop-based smart study planner built with Python and Tkinter. It helps students organize their subjects, automatically generate optimized study schedules, track progress, and stay consistent with their study goals.

---

## 🚀 Features

### 🧠 Smart Timetable Generation

* Automatically creates a daily study schedule
* Prioritizes subjects based on:

  * Exam date proximity
  * Subject difficulty
  * Study progress (goal vs logged hours)
* Allocates:

  * **120 minutes on weekdays**
  * **180 minutes on weekends**

---

### 📊 Progress Tracking & Analytics

* Tracks study sessions in minutes and converts to hours
* Visual bar charts for:

  * Hours studied per subject
* Goal tracking with progress bars
* Daily session completion stats

---

### 🔥 Streak System

* Tracks how many consecutive days you've studied
* Encourages consistency and discipline

---

### 📅 Exam Countdown

* Displays:

  * Next upcoming exam
  * Days remaining

---

### 📝 Notes System

* Add and save notes per subject
* Quick access from within the app

---

### 🎯 Goal Setting

* Set study goals (in hours) for each subject
* Monitor completion percentage visually

---

### 🔁 Rescheduling System

* Missed a session?
* Automatically reschedule it to future days

---

### 🎨 Theme Support

* Toggle between:

  * 🌙 Dark Mode
  * ☀ Light Mode

---

## 🖥️ Tech Stack

* **Python 3**
* **Tkinter** (GUI)
* **Matplotlib** (charts)
* **JSON** (data storage)

---

## 📁 Project Structure

```
.
├── main.py        # Main application file
├── data.json      # Stores all user data
```

---

## 💾 Data Storage

All user data is stored locally in `data.json`, including:

* Subjects
* Timetable
* Study sessions log
* Goals
* Notes
* Theme preference

---

## ▶️ How to Run

1. Install Python (3.x recommended)
2. Install required dependencies:

```bash
pip install matplotlib
```

3. Run the application:

```bash
python main.py
```

---

## 🧩 How It Works

### Priority Algorithm

Each subject is ranked using:

```
priority = (difficulty * 2 + deficit) / days_left
```

Where:

* **difficulty** → user-defined (1–5)
* **deficit** → remaining study hours to reach goal
* **days_left** → days until exam

Higher priority subjects get more study sessions.

---

## 🛠️ Key Functionalities

* Add/Edit/Delete subjects
* Generate timetable dynamically
* Mark sessions as completed
* Track study logs automatically
* Navigate day-by-day schedules
* View analytics dashboard

---

## ⚠️ Limitations

* Desktop only (Tkinter-based)
* No cloud sync (local storage only)
* No notifications/reminders

---

## 💡 Future Improvements

* Export timetable to PDF
* Mobile or web version
* Notifications & reminders
* AI-based study recommendations
* Multi-user profiles

---

## 📌 Author Notes

This project is ideal for:

* Students preparing for exams
* Portfolio projects (Python + GUI)
* Learning Tkinter + state management

---

## 📄 License

This project is open-source and free to use.

---

## 🙌 Contributing

Feel free to fork the project and improve it!

---
