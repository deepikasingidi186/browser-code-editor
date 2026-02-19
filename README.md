# Browser-Based Code Editor

A VS Code-style browser editor built with vanilla JavaScript and Express, fully containerized using Docker.

## Features

- Real-time keyboard event dashboard
- Ctrl/Cmd + S (Save)
- Ctrl/Cmd + Z (Undo)
- Ctrl/Cmd + Shift + Z (Redo)
- Tab (Indent 2 spaces)
- Shift + Tab (Outdent)
- Enter auto-indentation
- Ctrl/Cmd + / (Toggle comment)
- Ctrl/Cmd + K → Ctrl/Cmd + C (Chord shortcut)
- IME composition event logging
- Debounced syntax highlighting simulation (300ms)
- Undo/Redo history stack
- Cross-platform shortcut support (Windows/Mac)
- Exposed verification functions for automated testing

---

## Exposed Functions

For automated evaluation:

```js
window.getEditorState()
Returns:

json
Copy code
{
  "content": "string",
  "historySize": number
}
js
Copy code
window.getHighlightCallCount()
Returns number of times the highlight function executed.

Project Structure
pgsql
Copy code
browser-code-editor/
│
├── src/
│   └── index.html
│
├── server.js
├── package.json
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── README.md
Running Locally with Docker
1. Build and start
bash
Copy code
docker-compose up --build
2. Open in browser
arduino
Copy code
http://localhost:4000
Environment Variables
Defined in .env.example:

ini
Copy code
APP_PORT=3000
NODE_ENV=development
Healthcheck
Docker Compose includes a healthcheck to ensure the server is running before evaluation.

Notes
Uses keydown for shortcut handling.

Uses input for text changes and history tracking.

Uses composition events for IME support.

Debounce interval: 300ms.

yaml
Copy code

---

Save it.

---

Reply:

👉 **"README updated"**

Then we finalize submission checklist and you're done.