# Interactive Calculator App 🌌

A professional, modern, and responsive **Calculator Web Application** built with React.js, Tailwind CSS v4, and Framer Motion. Engineered for portfolio display and software development internship submissions, it blends a sleek **glassmorphic Material/Apple-inspired UI** with robust arithmetic parsing, global keyboard bindings, and persistent memory caching.

---

## 🚀 Live Demo & Presentation
- **Deploy Ready**: Configured for instant deployment on Vercel, Netlify, and GitHub Pages.
- **Default Theme**: Dark Mode by default.
- **Aesthetic**: Glassmorphism with floating ambient lights, micro-animations, and smooth transitions.

---

## ✨ Features

### 1. 🧮 Calculator Engines
- **Standard Mode**: Supports Addition, Subtraction, Multiplication, Division, Decimal numbers, grouping Parentheses, and Percentage operations.
- **Scientific Mode**: Instantly expands to support advanced math functions:
  - **Square Root** (`√`)
  - **Power / Exponent** (`^`)
  - **Trigonometric Functions** (`sin`, `cos`, `tan`)
  - **Logarithms** (`log` base-10, `ln` natural log)
  - **Universal Constants** (`π`, `e`)
- **Angle Modes**: Toggle between **DEG** (Degrees) and **RAD** (Radians) for trigonometric functions.
- **Real-Time Live Preview**: Dynamically computes and displays the running output preview in a subtle font *as you type*, without showing premature syntax warnings.
- **Robust Error Handling**: Gracefully handles and displays customized error feedback for division by zero (`Cannot divide by zero`), negative square roots (`Invalid input`), and unbalanced parentheses (`Mismatched parentheses`).

### 2. ⚡ UI & UX Experience
- **Startup Animation**: Loading splash screen with a pulse indicator on first launch or reload.
- **Framer Motion Micro-Interactions**: All button clicks trigger tactile scaling animations.
- **Glassmorphic Theme Switcher**: An animated pill toggle switches between Light and Dark mode with responsive floating backdrops.
- **Persistent Storage**: Retains history records and user theme configuration across reloads using `localStorage`.
- **Slide-out History Drawer**: Tracks up to 50 calculations with precise timestamps. Includes controls to recall expressions, copy historical answers, or clear history.
- **Quick Copy display**: Copy current equations or results with a click, complete with animated "Copied!" toast alerts.
- **Interactive Header**: Displays real-time live date and time.

### 3. ⌨️ Global Keyboard Bindings
Operate the calculator entirely from your keyboard with native mapping:

| Keyboard Key | Calculator Action | Description |
| :--- | :--- | :--- |
| `0` - `9` | `0` - `9` | Digits |
| `.` | `.` | Decimal separator |
| `+` | `+` | Add operation |
| `-` | `-` | Subtract operation |
| `*` | `×` | Multiply operation |
| `/` | `÷` | Divide operation |
| `^` | `^` | Exponent power operation |
| `%` | `%` | Postfix percent conversion |
| `(` / `)` | `(` / `)` | Math groupings |
| `s` | `√` | Square root function |
| `p` | `π` | Constant Pi |
| `e` | `e` | Constant e |
| `Enter` or `=` | `=` | Evaluate expression |
| `Backspace` | `⌫` | Delete last character |
| `Escape` or `c` | `AC` | Reset display / Clear All |

---

## 📂 Project Structure

```bash
src/
 ├── components/
 │    ├── Calculator.jsx     # Main state controller, headers, and grid keypad layouts
 │    ├── Display.jsx        # Dual-line output screen, horizontal scrolling, and copy toasts
 │    ├── Button.jsx         # Tactile keys with Framer Motion and keyboard trigger animations
 │    ├── History.jsx        # Slide-out history sidebar, timestamping, and expression recalls
 │    └── ThemeToggle.jsx    # Spring-motion theme switch toggler
 ├── hooks/
 │    └── useKeyboard.js     # Global window keyboard bindings and input translation Hook
 ├── utils/
 │    └── math.js            # Safe mathematical tokenizer & postfix evaluator (No eval())
 ├── App.jsx                 # Base entry layout, startup loading screens, and global themes
 ├── App.css                 # Custom keyframes for floating ambient light gradients
 ├── index.css               # Tailwind CSS directives, typography, and scrollbar resets
 └── main.jsx                # React DOM render mounting point
```

---

## 🛠️ Installation & Setup

1. **Clone or Navigate to the Workspace**:
   ```bash
   cd "d:/Skill Craft Intern/Task2"
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Start Development Server**:
   ```bash
   npm run dev
   ```

4. **Build for Production**:
   ```bash
   npm run build
   ```

---

## 🚀 Deployment Guide

### 1. Vercel
1. Install Vercel CLI: `npm install -g vercel`
2. Run `vercel` in the project root and follow the prompts.

### 2. Netlify
1. Build the production folder: `npm run build` (creates a `dist/` folder).
2. Drag and drop the `dist/` folder into the Netlify Web Console or deploy using the Netlify CLI.

### 3. GitHub Pages
1. Install gh-pages: `npm install gh-pages --save-dev`
2. Update your `package.json` to include:
   ```json
   "homepage": "https://username.github.io/repository-name",
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```
3. Update `vite.config.js` to define your base path:
   ```javascript
   export default defineConfig({
     base: '/repository-name/',
     plugins: [react(), tailwindcss()],
   })
   ```
4. Run `npm run deploy`.
