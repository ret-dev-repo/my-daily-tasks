# My Daily Tasks – Todo Application

A simple, responsive, static Todo Application built with **HTML5 and CSS3**. This project provides a single-page interface for organizing and tracking daily tasks.

> **Version:** 1.0  
> **Project type:** Static front-end prototype  
> **Technologies:** HTML5, CSS3

## Features

- Single-page interface titled **My Daily Tasks**
- New-task form containing:
  - Task title input
  - Due date input
  - Priority dropdown (Low, Medium, High)
  - Add Task button
- Task filter buttons: All, Active, and Completed
- Five sample tasks
- Checkbox beside each task
- Priority labels with different colors:
  - **Low:** Green
  - **Medium:** Yellow
  - **High:** Red
- Completed sample tasks displayed with a line-through
- Edit and Delete buttons displayed for each task
- Responsive layout for desktop and mobile screens

## Project Structure

```text
My-Daily-Tasks/
└── index.html
```

The CSS is included in the `<style>` element inside `index.html`, so no separate stylesheet is required.

## Getting Started

### Requirements

A modern web browser such as Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari. No server, package manager, or build tools are required.

### Run Locally

1. Download or clone this project.
2. Open the `my-daily-tasks` folder.
3. Open `index.html` in your web browser.
4. Resize the browser window to check the desktop and mobile layouts.

## Responsive Design

The page uses a CSS media query for screens with a maximum width of 600px. On smaller screens, the task form fields are stacked vertically, and task controls can wrap to fit the available width.

## Current Limitations

This is **Version 1.0**, a static design prototype. It does not include JavaScript or backend functionality.

- Add Task does not create a new task.
- All, Active, and Completed buttons do not filter the task list.
- Edit and Delete buttons are visual controls only.
- Checking a checkbox does not dynamically apply or remove the completed-task styling.
- Tasks are sample content and are not saved.

## Future Improvements

Possible next development stages:

### Version 2.0 – JavaScript

- Add new tasks dynamically.
- Edit and delete existing tasks.
- Mark tasks as completed or active.
- Make the All, Active, and Completed filters functional.
- Add form validation.

### Version 3.0 – Full-Stack Application

- Add user registration and login.
- Store tasks in a database.
- Allow users to manage tasks across devices.
- Add task search, sorting, and reminders.

## License

This project is available for learning and educational purposes. Add a license file if you intend to distribute it under a specific open-source license.
