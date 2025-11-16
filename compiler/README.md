# Full-Stack Online IDE

A modern, professional, web-based IDE with multi-language support, real-time terminal, AI-powered code assistance, and a beautiful, VS Code-inspired UI.

---

## 🚀 Features

- **Multi-language Support:** Python, JavaScript, Java, C++ (auto-detects on file upload)
- **Monaco Editor:** Advanced code editing with syntax highlighting, minimap, split view, find/replace, and formatting
- **File Management:** Multi-file tabs, drag-and-drop reordering, rename, delete, upload/download, and new file modal
- **Real-Time Terminal:** xterm.js-based output panel with color, copy, download, and execution time
- **AI Assistance:**
  - **AI Tutor:** Explains code, errors, and suggests improvements (Gemini API)
  - **AI Write:** Generates/refactors code from prompts
  - **AI Chat:** Chat with AI about your code, with markdown/code rendering
  - **Inline AI:** Write `#ai` or `//ai` comments in the editor to trigger inline code generation
- **Theme & Layout:**
  - Light/Dark mode toggle
  - Font size controls
  - Responsive, desktop-grade layout with resizable panels and collapsible sidebar
  - Modern, VS Code-like UI/UX
- **Command Palette:** Quick actions (run, clear, theme, etc.) via Ctrl+P
- **Auto-save & Recovery:** Code is auto-saved to localStorage and restored on reload
- **Keyboard Shortcuts:** Run code, open palette, format, split editor, close tab, etc.
- **Status Bar:** Shows file, language, and status
- **Security:** Sandboxed code execution, CORS, and API key protection

---

## 🛠 Tech Stack

- **Frontend:**
  - React 19 + Vite
  - Mantine UI (modern, accessible components)
  - Monaco Editor (VS Code engine)
  - xterm.js (real-time terminal)
  - react-markdown (AI chat rendering)
  - @tabler/icons-react (icon set)
- **Backend:**
  - Node.js + Express
  - child_process.spawn for code execution (Python, JS, Java, C++)
  - Google Gemini API (AI Tutor/Write/Chat)
  - CORS, dotenv
- **Other:**
  - LocalStorage for persistence
  - .env for secrets

---

## 🏗️ Architecture

- **Frontend:**
  - Modular React components: EditorPane, FileTabs, HeaderBar, AISidebar, CommandPalette, etc.
  - State management via React hooks
  - Theme and layout handled with MantineProvider
- **Backend:**
  - `/run` endpoint: Compiles/runs code, returns stdout/stderr
  - `/tutor` endpoint: Sends prompt to Gemini API, returns AI response
  - In-memory recent runs
  - Sandboxed, temp files for Java/C++

---

## ⚡ Setup & Installation

### Prerequisites
- Node.js 16+
- npm
- Python 3.x
- Java JDK (javac)
- g++ (C++ compiler)
- Google Gemini API key

### 1. Clone the repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a `.env` file:
```
PORT=3001
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3. Frontend Setup
```bash
cd ../frontend
npm install
```

### 4. Running the Application
- **Start backend:**
  ```bash
  cd backend
  node server.js
  ```
- **Start frontend:**
  ```bash
  cd frontend
  npm run dev
  ```
- Open [http://localhost:5173](http://localhost:5173)

---

## 💻 Usage Guide
- **Switch language:** Use the dropdown in the header or per file tab
- **Add/rename/delete files:** Use the tab bar or right-click
- **Split view:** Use the split button for side-by-side editing
- **Theme:** Toggle with the sun/moon icon
- **Run code:** Click Run or press Ctrl+Enter
- **Input:** Enter stdin in the input box (or use inline input in the output panel if enabled)
- **Output:** See results, copy, or download
- **AI Tutor/Write/Chat:** Use the sidebar for explanations, code generation, or chat
- **Inline AI:** Type `#ai` or `//ai` comments in the editor and press Enter
- **Format code:** Click Format or use Ctrl+Shift+F
- **Find/replace:** Ctrl+F in the editor
- **Keyboard shortcuts:** See the shortcuts modal for a full list
- **Resizable panels:** Drag to resize editor/input/output/sidebar

---

## 🌐 Deployment Notes
- **Frontend:** Deploy on Netlify, Vercel, or any static host
- **Backend:**
  - For full language support (Java/C++), deploy on a VPS or Docker host with all compilers installed
  - Render/Heroku/etc. may not support system compilers (Java/C++)
  - Use `.env` for secrets
- **Security:**
  - Code execution is sandboxed but not fully isolated—do not expose to untrusted users without further hardening
  - API keys are never exposed to the frontend

---

## 🤝 Contributing
1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to your branch
5. Create a Pull Request

---

## 📄 License
MIT 

## Java & C++ Support on Render and Limited Hosts

By default, Java and C++ require system compilers (javac, g++). On Render.com and similar platforms, these compilers may not be available. To ensure Java and C++ code execution always works:

1. **Remote API Fallback:**
   - The backend supports remote code execution via APIs like Piston or JDoodle.
   - Set the following in your backend `.env`:
     ```
     USE_REMOTE_COMPILER=true
     REMOTE_COMPILER_URL=https://emkc.org/api/v2/piston/execute
     REMOTE_COMPILER_KEY=your_api_key_if_required
     ```
   - If `USE_REMOTE_COMPILER` is true, Java and C++ code will be sent to the remote API. Python and JavaScript still run locally.
   - If neither local nor remote is available, users will see a clear error message.

2. **Obtaining an API Key:**
   - For Piston: See https://github.com/engineer-man/piston for API details (public instance may not require a key, but for production use, self-host or obtain a key).
   - For JDoodle or Sphere Engine: Sign up for an account and use their API credentials.

3. **Local Development:**
   - If you have Java and C++ compilers installed, set `USE_REMOTE_COMPILER=false` (or remove it) to use local execution.

4. **Frontend:**
   - The UI will show clear errors if Java/C++ execution is unavailable or misconfigured. 

## 🖥️ Interactive Terminal Backend (WebSocket)

- The backend WebSocket server (`ws-server.js`) supports robust, interactive code execution for Python, JavaScript, Java, and C++.
- **Unlimited runs:** Each code run uses a unique temp file in the OS temp directory (safe for Windows, Linux, and cloud hosts like Render).
- **No file conflicts:** Files are never reused; all temp files are cleaned up after each run.
- **Race-condition safe:** A `busy` flag ensures a new run cannot start until the previous process is fully closed and files are deleted, preventing file lock errors on Windows.
- **No hardcoded paths:** All temp files are created in the OS temp directory using absolute paths.
- **Cloud-ready:** Works out of the box on Render, Heroku, VPS, or any host with Python/Node/Java/g++ installed.
- **Input/output:** All user input and output is handled in real time via the terminal (xterm.js) in the frontend.

### How it works
- When you click Run, the frontend sends your code to the backend via WebSocket.
- The backend writes your code to a unique temp file in the OS temp directory, runs it, and streams output back to the frontend.
- If your code requests input, you type directly in the terminal; input is sent to the backend and written to the process's stdin.
- When the process exits, all temp files are deleted and the backend is ready for the next run.
- If you try to run code while a previous process is still cleaning up, you'll get a clear error message to wait a moment.

### Deployment (Render/Cloud)
- Deploy the backend WebSocket server (`ws-server.js`) as a separate service.
- Make sure your environment has Python, Node.js, Java, and g++ installed for full language support.
- The server listens on port 3002 by default (configurable).
- The frontend connects to the WebSocket server at `ws://<your-backend-host>:3002`.
- No persistent files or directories are required; all temp files are managed in the OS temp dir and cleaned up automatically.

### Troubleshooting
- **No such file or directory:** This error is now prevented by unique temp files and the busy flag. If you ever see it, make sure only one backend server is running and that you have the latest code.
- **File lock errors on Windows:** The busy flag ensures all files are deleted only after the process is fully closed, preventing file lock issues.
- **Unlimited runs:** You can run the same file or language as many times as you want, with no errors or conflicts.

## 🚀 Deploying the WebSocket Backend (ws-server.js)

1. **Prepare your backend:**
   - Ensure your `ws-server.js` includes CORS logic to allow connections from your frontend's origin (see code comments).
   - Make sure all dependencies are listed in `package.json` (e.g., ws, child_process, etc.).
   - For Render or cloud hosts, use `process.env.PORT` or default to 3002:
     ```js
     const port = process.env.PORT || 3002;
     const wss = new WebSocket.Server({ port });
     ```

2. **Deploy to Render:**
   - Create a new Web Service on Render.
   - Set the build/run command to `node ws-server.js`.
   - Set the environment variable `PORT` to `10000` (or any available port Render assigns).
   - Make sure your frontend connects to `wss://<your-render-app>.onrender.com` (use `wss://` for secure WebSocket in production).

3. **CORS/Origin:**
   - The backend should only accept WebSocket connections from your frontend's URL (see CORS logic in ws-server.js).
   - If you deploy your frontend elsewhere (Netlify, Vercel, etc.), add that origin to the allowed list.

4. **Frontend connection:**
   - In your frontend, set the WebSocket URL to your deployed backend, e.g.:
     ```js
     const WS_URL = 'wss://<your-render-app>.onrender.com';
     ```

5. **No persistent storage needed:**
   - All temp files are managed in the OS temp dir and cleaned up after each run.

6. **Troubleshooting:**
   - If you see CORS errors, check your allowed origins in ws-server.js.
   - If the port is in use, try another or let Render assign one.
   - Always use `wss://` for secure WebSocket in production. 