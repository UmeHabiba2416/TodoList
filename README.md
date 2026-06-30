# To-Do List Web App

A simple, dynamic To-Do list built with **HTML, CSS, and Vanilla JavaScript** (no frameworks, no libraries). Users can add, complete, and remove tasks — all updates happen instantly in the browser without reloading the page.

## Features

- Add new tasks via input field + Add button (or just press Enter)
- Mark tasks as complete/incomplete by clicking on the task text (toggles strikethrough style)
- Remove tasks with the ✕ button
- Empty-state message shown when there are no tasks
- Clean, responsive UI with smooth animations

## Files

| File         | Purpose                                      |
|--------------|-----------------------------------------------|
| `index.html` | Page structure (input, add button, list)      |
| `style.css`  | Styling and layout                            |
| `script.js`  | App logic (add, complete, remove tasks)       |

## How It Works

1. **Adding a task**: Typing in the input and clicking "Add" (or pressing Enter) creates a new `<li>` element containing the task text and a remove button, which is appended to the task list (`<ul>`).
2. **Completing a task**: Clicking the task text toggles a `completed` CSS class on the `<li>`, which applies a strikethrough style.
3. **Removing a task**: Clicking the ✕ button removes that specific `<li>` from the DOM.
4. **Empty state**: A helper function checks the number of items in the list and shows/hides the "No tasks yet" message accordingly.

All of this happens through DOM manipulation and event listeners — there's no page reload and no backend/server involved.

## Setup & Running Locally

### Option 1: VS Code + Live Server (recommended)
1. Open the project folder in VS Code.
2. Install the **Live Server** extension (if not already installed).
3. Right-click `index.html` → **Open with Live Server**.
4. The app will open in your browser at something like `http://127.0.0.1:5500`.

### Option 2: Open directly in browser
1. Just double-click `index.html`, or open it via **File > Open** in Chrome.

No build tools, installs, or dependencies required.

## Testing Checklist

- [ ] Add a task using the Add button
- [ ] Add a task using the Enter key
- [ ] Click a task to mark it complete (strikethrough applies)
- [ ] Click again to unmark it
- [ ] Remove a task using the ✕ button
- [ ] Confirm the "No tasks yet" message appears when the list is empty
- [ ] Confirm the UI updates instantly with no page reload

## Possible Future Enhancements

- Persist tasks using `localStorage` so they survive page refresh
- Add task editing (double-click to rename)
- Add due dates / priority levels
- Filter tasks (All / Active / Completed)
