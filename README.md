# ✅ To-Do List App

A clean, responsive, and interactive To-Do List web application built with **HTML**, **CSS**, and **JavaScript**.  
Users can add tasks, mark them as completed, delete them, and all tasks are saved automatically using **LocalStorage**.

---

## 🚀 Demo
🔗 https://shraddhapant21-star.github.io/todo-list-app/

---

## ✨ Features

- ✔️ Add new tasks  
- ✔️ Mark tasks as completed  
- ❌ Delete tasks instantly  
- 💾 Auto-save using LocalStorage  
- ⌨️ Add tasks quickly with the Enter key  
- 🎨 Clean UI with custom icons and subtle animations  

---

## 📸 Screenshot
![To-Do List App Screenshot](images/Capture.JPG)

---

## 🛠️ Tech Stack
- **HTML5**
- **CSS3**
- **JavaScript (DOM + LocalStorage)**

---

## 📘 How It Works

### ➕ Adding a Task
Users can:
- Type in the input box and press **Enter**, or  
- Click the **Add Task** button.

### ✔️ Marking a Task as Completed
- Click on a task → toggles a check icon and line-through effect.

### ❌ Deleting a Task
- Click the red **× icon** to remove the task instantly.

### 💾 Auto-Saving Tasks
Data is stored in **LocalStorage**:

```js
localStorage.setItem("data", listContainer.innerHTML);