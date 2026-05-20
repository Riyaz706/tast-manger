# Source Directory

This directory contains the core source code for the React Task Manager application, including the application entry points, components, assets, and global stylesheet configuration.

## Table of Contents

- [About the Directory](#about-the-directory)
- [Application Entry Flow](#application-flow-and-entry)
- [File Schema and Architecture](#file-schema-and-architecture)
- [Routes and component integration](#routes-and-component-integration)
- [Styling System](#styling-system)

## About the Directory

The `src/` directory is the main working folder where the client-side code is written. It is processed by Vite using ES Modules and bundled into HTML, CSS, and JS bundles during compilation.

## Application Entry Flow

The entry path of the application proceeds as follows:

1. **`index.html`**: The browser loads the root HTML file, which contains a single entry container `<div id="root"></div>` and references `src/main.jsx`.
2. **`src/main.jsx`**: The React entry script mounts the application onto the `root` DOM element and activates React's strict development checking mode.
3. **`src/App.jsx`**: Represents the root visual container. It imports stylesheets and mounts the primary logical component `TaskManager`.

## File Schema and Architecture

The root of the `src` directory contains the following configuration and setup files:

| File | Type | Purpose | Imports / Dependencies |
| :--- | :--- | :--- | :--- |
| `main.jsx` | React Entry | Bootstraps the React virtual DOM tree and mounts it to `div#root`. | `react`, `react-dom`, `App.jsx`, `index.css` |
| `App.jsx` | React Root Component | Sets up the main container layout and imports child views. | `components/TaskManager.jsx` |
| `index.css` | Global CSS | Imports Tailwind CSS v4 layers and variables. | Tailwind CSS import direct rules |
| `App.css` | Component CSS | Declares specific UI padding and container layout configurations. | None |

## Routes and Component Integration

The application is structured around a single viewport with dynamic UI updates based on internal React state:

- **Component Rooting**: The application structure is flat, meaning there is no URL-based router. Instead, component toggles and local conditional rendering are used to display lists and update views.
- **Subdirectories**:
  - `components/`: Contains all logic and UI components responsible for the task manager's workflows. See the [Components README](file:///Users/mdriyaz/.gemini/antigravity/scratch/tast-manger/src/components/README.md) for more details.
  - `assets/`: Contains media and graphical resources loaded directly into the component bundle. See the [Assets README](file:///Users/mdriyaz/.gemini/antigravity/scratch/tast-manger/src/assets/README.md) for more details.

## Styling System

The project uses Tailwind CSS v4 for styling. 
- Global CSS utilities are imported via `@import "tailwindcss";` in `src/index.css`.
- Standard components style overrides are managed via standard CSS selectors in `src/App.css` and local layout styling where appropriate.
