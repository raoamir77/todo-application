# My Daily Tasks — Todo Application

A static, responsive Todo Application created for DigiSkills 3.0 Batch-05, Full Stack Development with MERN, Hands-on Exercise No. 1.

## Features
- Semantic HTML5 structure (`header`, `main`, `section`, `form`, lists, and `footer`).
- Task title, due date, priority selector, and Add Task button.
- All, Active, and Completed filter buttons.
- Five sample tasks with checkbox, priority, due date, and Edit/Delete controls.
- Low, Medium, and High priority colors.
- Completed tasks use line-through styling.
- Responsive form and task layout for mobile, tablet, and desktop.

> This is intentionally a static first version. Buttons and form controls are visual only; JavaScript functionality is outside the scope of Exercise 1.

## Project structure
```text
todo-application/
├── index.html
├── css/
│   └── style.css
└── README.md
```

## Run locally
Open `index.html` in a web browser. No package installation or build step is required.

## Git workflow
```bash
git init
git status
git add index.html css/style.css README.md
git commit -m "Create semantic HTML todo structure"
git add css/style.css
git commit -m "Style todo application"
git add css/style.css
git commit -m "Make todo layout responsive"
git log --oneline
```

## Publish on GitHub
1. Create a **public** repository named `todo-application` on GitHub. Do not initialize it with a README (this project already has one).
2. In this project folder, run:
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/todo-application.git
   git push -u origin main
   ```
3. Replace `YOUR-USERNAME` with your actual GitHub username.
4. Add your real repository URL to the assignment document.
