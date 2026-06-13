# Bridging-React-with-Non-React-Libraries-Chart.js-Integration-

# Building an Application Safety Net with Error Boundaries in React

## Project Description

This project demonstrates how Error Boundaries can be used in React to prevent an entire application from crashing when a component throws an error.

The application simulates a social media dashboard that contains a weather widget. If the weather widget receives corrupted or missing data, it throws an error. The Error Boundary catches the error and displays a fallback user interface while keeping the rest of the dashboard functional.

## Features

* React Error Boundary using a Class Component
* Uses getDerivedStateFromError to catch rendering errors
* Displays a fallback UI when a component crashes
* Prevents the entire application from becoming unusable
* Simulates normal and corrupted weather data

## Technologies Used

* React
* Vite
* JavaScript
* CSS

## How to Run

1. Clone the repository

```bash
git clone <repository-url>
```

2. Navigate to the project folder

```bash
cd project-folder
```

3. Install dependencies

```bash
npm install
```

4. Start the development server

```bash
npm run dev
```

## Normal Test Cases

1. Normal Weather button displays Seattle weather information.
2. Hot Weather button displays Phoenix weather information.
3. Cold Weather button displays Chicago weather information.

## Edge Test Cases

1. Missing Data button triggers the Error Boundary fallback UI.
2. Corrupted Data button triggers the Error Boundary fallback UI.
3. Undefined Data button triggers the Error Boundary fallback UI.

## Learning Outcomes

* Learned why Error Boundaries are implemented using Class Components.
* Learned how getDerivedStateFromError catches rendering errors.
* Learned how to display a fallback UI instead of crashing the entire application.
* Learned how Error Boundaries improve application reliability and user experience.
