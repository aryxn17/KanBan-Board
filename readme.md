# 🧩 Advanced Kanban Board

A modern, Trello-inspired Kanban board built using **pure HTML, CSS, and JavaScript**, featuring drag-and-drop task management, real-time search, and persistent state using localStorage.

---

## 🚀 Live Features

* 📌 **Task Management**

  * Add, edit, and organize tasks across columns
  * Inline editing (no popups)

* 🎯 **Drag & Drop System**

  * Smooth task reordering within and across columns
  * Position-aware drop logic (precise placement)

* 🔍 **Search & Filter**

  * Real-time filtering of tasks across all columns

* 🌗 **Dark / Light Theme**

  * Toggle theme with persistent user preference
  * Carefully designed light theme with proper color hierarchy

* 🎨 **Modern UI/UX**

  * Glassmorphism-inspired design
  * Column-based color identity (To Do / Doing / Done)
  * Micro-interactions (hover, scaling, transitions)

* 💾 **Persistent Storage**

  * Data stored locally using `localStorage`
  * No backend required

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript
* **State Management:** Browser `localStorage`
* **Drag & Drop:** Native HTML5 Drag API

---

## 📂 Project Structure

```
kanban-board/
│── index.html   # Complete application (HTML + CSS + JS)
```

---

## ⚙️ How It Works

### 1. State Management

All tasks are stored in a structured object:

```js
{
  todo: [],
  doing: [],
  done: []
}
```

This state is:

* Updated dynamically on user interaction
* Persisted in `localStorage`
* Re-rendered on page load

---

### 2. Drag-and-Drop Logic

* Uses native `dragstart`, `dragover`, and `dragend` events
* Calculates drop position using element bounding boxes
* Ensures precise insertion before/after tasks

---

### 3. Search Algorithm

* Real-time filtering using:

```js
task.toLowerCase().includes(query.toLowerCase())
```

* Efficient O(n) scan across all tasks

---

### 4. Theming System

* Implemented using **CSS variables**
* Theme preference stored in `localStorage`
* Dynamic switching via class toggle

---

## 🧠 Key Concepts Demonstrated

* DOM manipulation & event handling
* Client-side state persistence
* Drag-and-drop UX engineering
* Responsive UI design
* Semantic theming with CSS variables
* Real-time filtering algorithms

---

## 📸 Preview

*Add screenshots or GIFs here*

---

## 🏗️ Setup & Usage

1. Clone the repository

```bash
git clone https://github.com/aryxn17/kanban-board.git
```

2. Open the project

```bash
cd kanban-board
```

3. Run

* Simply open `index.html` in your browser

---

## ✨ Future Improvements

* 🔐 Authentication & multi-user boards
* ☁️ Cloud sync (Firebase / Supabase)
* 📅 Due dates & reminders
* 🏷️ Task priorities & labels
* 📊 Analytics dashboard

---

## 📌 Resume Description

> Built an advanced Kanban board with drag-and-drop task management, real-time search, and theme persistence using localStorage, featuring a responsive and modern UI.

---

## 🤝 Contributing

Feel free to fork this project and enhance it!

---

## 📄 License

This project is open-source and available under the MIT License.