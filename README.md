# 📝 Notes App

A simple sticky notes web app built with **HTML, CSS, and JavaScript**.
Users can create, edit, and delete notes, which are saved in the browser's **localStorage** so they persist even after refreshing or closing the page.

---

## 🚀 Features

* Add new notes with a single click.
* Edit notes directly (content is editable).
* Delete notes using the trash icon.
* Notes are automatically saved to **localStorage**.
* Data persists across sessions.

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3**
* **JavaScript (ES6)**
* **localStorage API**

---

## 📖 How It Works

1. On page load, notes are fetched from `localStorage` and displayed.
2. Clicking the **Add Note** button creates a new editable note.
3. Each note has a delete button (🗑️) to remove it.
4. Editing a note automatically updates `localStorage`.
5. Pressing **Enter** inserts a line break inside a note instead of creating a new note.

---