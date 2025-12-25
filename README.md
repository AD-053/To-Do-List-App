# To-Do List App

A modern, responsive to-do list application built with vanilla JavaScript, HTML, and CSS. Features persistent storage using localStorage to maintain tasks across browser sessions.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Features

- **Add Tasks**: Enter tasks via an intuitive input field with a single click
- **Mark Complete**: Click on tasks to toggle completion status with visual strikethrough
- **Delete Tasks**: Remove tasks using the × button on each item
- **Persistent Storage**: Tasks are automatically saved to localStorage and restored on page reload
- **Responsive Design**: Clean, centered layout with gradient background
- **Text Wrapping**: Long task descriptions wrap properly without overlapping controls
- **Visual Feedback**: Hover effects and custom checkbox icons for better UX

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with flexbox, gradients, and custom positioning
- **JavaScript (ES6)**: DOM manipulation, event handling, and localStorage API

## File Structure

```
To-Do List App/
├── index.html          # Main HTML structure
├── script.js           # Application logic and data persistence
├── style.css           # Styling and responsive layout
└── images/             # Icon assets
    ├── icon.png        # App header icon
    ├── checked.png     # Completed task icon
    └── unchecked.png   # Unchecked task icon
```

## Usage

1. Open `index.html` in a web browser
2. Type your task in the input field
3. Click the "Add" button to create a new task
4. Click on a task to mark it as complete/incomplete
5. Click the × symbol to delete a task
6. Tasks are automatically saved and will persist after refreshing the page

## Key Functionalities

### Add Task
```javascript
function addTask() - Validates input and creates new list items with delete buttons
```

### Toggle Completion
Click listener on list items toggles the "checked" class for visual completion state

### Data Persistence
- `saveData()`: Saves current task list to localStorage
- `showTask()`: Loads and displays tasks from localStorage on page load

## Design Highlights

- Gradient background (darkred to darkblue)
- White card container with rounded corners
- Purple action button with hover states
- Custom checkbox icons using ::before pseudo-elements
- Proper text wrapping with adequate padding for controls

## Browser Compatibility

Compatible with all modern browsers that support:
- ES6 JavaScript
- localStorage API
- CSS Flexbox
- CSS Gradients

## 👨‍💻 Author

**Autanu Datta**

- GitHub: [@AD-053](https://github.com/AD-053)
- Repository: [To-Do List App](https://github.com/AD-053/To-Do-List-App)

---