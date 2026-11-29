# Todo List Web Application

A full-stack task management web application built with **React**, **Redux**, and **Firebase**, featuring user authentication, profile management, and complete CRUD operations for personal todos.

🔗 **Live Demo:** [https://todo-list-sufi.vercel.app/](https://todo-list-sufi.vercel.app/)

---

## ✨ Features

- **User Authentication:** Sign up, log in, and manage user sessions via Firebase Authentication (`SignUp.js`, `Login.js`, `authAction.js`).
- **State Management:** Centralized state handling for authentication and todo items using Redux (`store.js`, `authReducer.js`, `todoSlice.js`)[cite: 1].
- **Task Management (CRUD):**
  - Create new todos (`CreateTodo.js`)[cite: 1]
  - View and manage all tasks (`Todos.js`, `Todo.js`)[cite: 1]
  - Edit existing tasks (`EditToDo.js`)[cite: 1]
  - Delete tasks with confirmation (`DeleteToDo.js`)[cite: 1]
- **User Profile & Navigation:** Dedicated profile view (`Profile.js`), shared navigation layout (`Header.js`, `SharedHeader.js`), reusable modals (`Model.js`), and custom 404 error handling (`Error.js`)[cite: 1].

---

## 🛠️ Tech Stack

- **Frontend:** React, HTML5, CSS3[cite: 1]
- **State Management:** Redux / Redux Toolkit (`todoSlice.js`, `authReducer.js`)[cite: 1]
- **Backend & Auth:** Firebase (`firebase.js`, `firebaseConfig.js`)[cite: 1]
- **Deployment:** Vercel

---

## 📁 Project Structure

```text
todo_list/
├── public/
│   ├── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── action/
│   │   └── authAction.js        # Authentication action creators
│   ├── assets/
│   │   ├── css/                 # Application stylesheets (App.css, index.css, footer.css)
│   │   └── img/                 # Static images and 404 illustration
│   ├── components/
│   │   ├── DeleteToDo.js        # Todo deletion handler/modal
│   │   ├── EditToDo.js          # Todo editing component
│   │   ├── Header.js            # Top navigation bar
│   │   ├── Model.js             # Reusable modal component
│   │   ├── Profile.js           # User profile component
│   │   └── Todo.js              # Individual todo item card/row
│   ├── pages/
│   │   ├── AboutUs.js           # About page
│   │   ├── CreateTodo.js        # Page/form to add a new todo
│   │   ├── Error.js             # 404 Not Found page
│   │   ├── Home.js              # Landing / home page
│   │   ├── Login.js             # User login page
│   │   ├── SharedHeader.js      # Shared layout wrapper with header
│   │   ├── SignUp.js            # User registration page
│   │   └── Todos.js             # Main todo list dashboard
│   ├── store/
│   │   ├── authReducer.js       # Authentication state reducer
│   │   ├── store.js             # Redux store configuration
│   │   └── todoSlice.js         # Redux slice for todo state & operations
│   ├── utils/
│   │   ├── common.js            # Shared helper utilities
│   │   ├── firebase.js          # Firebase initialization
│   │   ├── firebaseConfig.js    # Firebase project configuration
│   │   └── messages.js          # Validation and UI feedback messages
│   ├── App.js                   # Root application component & routing
│   └── index.js                 # Application entry point
├── .env                         # Environment variables
├── .gitignore
└── package.json
```[cite: 1]

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16 or higher recommended)
- **npm** or **yarn**
- A **Firebase** project with Authentication and Firestore/Database enabled[cite: 1]

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/sufiyan-akbani/todo_list.git](https://github.com/sufiyan-akbani/todo_list.git)
   cd todo_list
