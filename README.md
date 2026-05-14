# Todo App

A simple, elegant todo application built with vanilla JavaScript, HTML, and CSS.

## Features

- ✅ Add, complete, and delete tasks
- 🎯 Filter tasks by status (All, Active, Completed)
- 💾 Persistent storage using localStorage
- 🎨 Beautiful gradient UI with smooth animations
- 📊 Task statistics dashboard
- 🔒 XSS protection with HTML escaping

## Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools required

### Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd todo-app
```

2. Open `index.html` in your browser, or serve it locally:
```bash
npm start
# or
python -m http.server 8000
```

3. Navigate to `http://localhost:8000` in your browser

## Usage

1. **Add a Task**: Type in the input field and press Enter or click "Add Task"
2. **Complete a Task**: Check the checkbox next to the task
3. **Delete a Task**: Click the "Delete" button
4. **Filter Tasks**: Use the filter buttons to view All, Active, or Completed tasks
5. **View Stats**: See total and completed task counts at the bottom

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Flexbox layout, gradient backgrounds, animations
- **JavaScript (ES6)**: Class-based architecture, localStorage API
- **LocalStorage**: Client-side data persistence

## Project Structure

```
todo-app/
├── index.html      # Main HTML file
├── styles.css      # Styling and animations
├── app.js          # Application logic
├── package.json    # Project metadata
└── README.md       # This file
```

## Features Details

### Task Management
- Tasks are stored in localStorage and persist across sessions
- Each task has a unique ID, text, completion status, and creation timestamp
- Input validation prevents empty tasks

### Security
- XSS protection via HTML escaping
- All user input is sanitized before display

### Responsive Design
- Mobile-friendly interface
- Adapts to different screen sizes
- Touch-friendly buttons and controls

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Future Enhancements

- [ ] Task categories/tags
- [ ] Due dates and reminders
- [ ] Drag-and-drop reordering
- [ ] Dark mode
- [ ] Export/import functionality
- [ ] Task priority levels

## License

MIT License - feel free to use this project for personal or commercial purposes

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
