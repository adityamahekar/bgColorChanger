# 🎨 Background Color Changer (React + Tailwind)

A simple React project that allows users to change the **background color of the page** by clicking different color buttons.

---

## 🚀 Features

- Dynamic background color change
- Built using **React + Tailwind CSS**
- Smooth transition effect
- Beginner friendly project
- Multiple color options

---

## 🛠️ Tech Stack

- React
- Tailwind CSS
- Vite
- JavaScript

---

## 📸 Screenshots

### UI Layout

![bg Color Changer](./img/p1.png)

### Background Color Change

![bg Color Changer](./img/p2.png)

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/bg-color-changer.git
```

### 2️⃣ Go to project folder

```bash
cd bg-color-changer
```

### 3️⃣ Install dependencies

```bash
npm install
```

### 4️⃣ Run the project

```bash
npm run dev
```

Project will run on:

```
http://localhost:5173
```

---

## 💡 How It Works

The project uses **React useState** to store the current background color.

```jsx
const [color, setColor] = useState("white")
```

When a button is clicked:

```jsx
<button onClick={() => setColor("red")}>
  Red
</button>
```

The background color updates dynamically:

```jsx
<div style={{ backgroundColor: color }}>
```

---

## 🎯 Example Colors

- Red
- Green
- Yellow
- Orange
- Blue
- Purple
- Brown
- Khaki

---

## 📂 Project Structure

```
bg-color-changer
│
├── img
│   ├── p1.png
│   └── p2.png
│
├── src
│   ├── App.jsx
│   └── main.jsx
│
├── package.json
└── README.md
```

---

## 📜 License

This project is open source and free to use.

-------------------------------------------------------------------------------------------------------------

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
