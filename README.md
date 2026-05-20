# Task Manager Application

This repository contains a clean, client-side Task Management Application built using React, Vite, and Tailwind CSS v4. It features task creation, input validation, priority tagging, completion toggling, and task removal, all managed with local React state.

## Table of Contents

- [About the Project](#about-the-project)
- [Technology Stack](#technology-stack)
- [Installation and Setup](#installation-and-setup)
- [Data Structure and State Schema](#data-structure-and-state-schema)
- [Application Flow and Architecture](#application-flow-and-architecture)
- [Available Scripts](#available-scripts)
- [Directory Structure](#directory-structure)

## About the Project

The Task Manager is designed to provide a lightweight, responsive interface for organizing daily tasks. Users can add tasks with customized priority levels (Low, Medium, or High) and manage their progress. The application enforces validation to ensure input integrity (e.g., minimum character length for titles) and provides summary statistics of task completion.

## Technology Stack

The application utilizes a modern frontend technology stack:

- **React 19**: Leverages modern React component practices, local state hooks (`useState`), and declarative rendering.
- **Vite 7**: Serves as the bundler and dev server, providing near-instantaneous Hot Module Replacement (HMR) and optimized assets.
- **Tailwind CSS v4**: Provides utility classes for rapid UI development and modern styling.

## Installation and Setup

### Prerequisites

Ensure you have Node.js (version 18.x or higher recommended) and npm installed.

### Step-by-Step Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Riyaz706/tast-manger.git
   cd tast-manger
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Launch the local development server:
   ```bash
   npm run dev
   ```

4. Open the application:
   Navigate to the local URL provided by the terminal (typically `http://localhost:5173`).

## Data Structure and State Schema

Tasks are modeled as structured JavaScript objects and managed in the main `TaskManager` state array. The schema for a task is defined below:

| Field | Type | Description | Constraints / Default |
| :--- | :--- | :--- | :--- |
| `id` | `number` | A unique identifier for the task. | Generated using `Date.now()`. |
| `title` | `string` | The text content or title of the task. | Required; must be at least 3 characters. |
| `priority` | `string` | The priority category of the task. | Must be one of: `"Low"`, `"Medium"`, or `"High"`. Default is `"Low"`. |
| `completed` | `boolean` | Tracks whether the task is complete. | Default is `false`. |

## Application Flow and Architecture

The application is structured as a Single Page Application (SPA). There are no router-based pages. Instead, routing is simulated dynamically through hierarchical component structures and state synchronization.

### Component Hierarchy

```
App
└── TaskManager (Main state holder and controller)
    ├── AddTaskForm (Input collection and validation)
    └── TaskList (Container listing tasks)
        └── TaskItem (Individual task item displaying actions)
```

### Component Communication and Routing

- **State Management**: The central task state array (`tasks`) is declared in `TaskManager.jsx`.
- **Downward Data Flow**: `TaskManager` passes the `tasks` array down to `TaskList`, which iterates and passes each task object to `TaskItem`.
- **Upward Event Flow**: Action handlers such as `addTask`, `toggleTask`, and `deleteTask` are defined in `TaskManager` and passed down as callbacks to child components (`AddTaskForm` and `TaskItem`) to update the state safely.

## Available Scripts

In the project directory, you can run the following scripts:

- **`npm run dev`**: Starts the development server using Vite.
- **`npm run build`**: Compiles and bundles the application for production deployment into the `dist/` directory.
- **`npm run lint`**: Inspects the codebase using ESLint to identify code quality issues.
- **`npm run preview`**: Serves the production build locally for verification before deployment.

## Directory Structure

```
tast-manger/
├── public/                 # Static assets copied directly to build output
├── src/                    # Source code
│   ├── assets/             # Build-time assets imported into React components
│   ├── components/         # Reusable React UI components
│   ├── App.jsx             # Root layout component
│   ├── main.jsx            # Application entry point
│   ├── index.css           # Global CSS variables and tailwind imports
│   └── App.css             # Component-specific styles for App
├── package.json            # Project dependencies and script declarations
├── vite.config.js          # Vite compilation configurations
└── eslint.config.js        # ESLint rule declarations
```
