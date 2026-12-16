# Join

A Kanban project management tool, built as a team project at the Developer Akademie. Create tasks, move them across the board by drag and drop, and see at a glance where everything stands.

**Live demo:** [johannesstuschka.at/join](https://johannesstuschka.at/join/)

> Join is a learning project: passwords are stored unencrypted. Please use the guest login or made-up data, never a real password.

## Features

- **Sign up and log in**, or try everything right away with the guest login
- **Summary** with a greeting for the time of day, the number of tasks per column, the urgent tasks and the next urgent deadline
- **Board** with four columns (To do, In progress, Await feedback, Done), drag and drop and a task search
- **Add Task** with title, description, due date, priority (Urgent, Medium, Low), category (User Story, Technical Task), assigned contacts and subtasks
- **Contacts**: add, edit and delete contacts
- All data is stored in a **Firebase Realtime Database**
- Responsive from phone to desktop

## Tech

HTML, CSS and JavaScript without a framework. The data goes through the REST API of the Firebase Realtime Database.

## Run locally

1. Clone the repository.
2. Open `index.html` with a local web server, e.g. the Live Server extension in VS Code.

The app connects to the Firebase database set in `js/firebase.js`.

## Team

Built by [Johannes Stuschka](https://github.com/johannes-stuschka) and [Sebastian Dymarz](https://github.com/SebastianDymarzDev).

My part: the login, Add Task and Contacts with all their submenus, plus the database connection. We solved the tricky bugs together.
