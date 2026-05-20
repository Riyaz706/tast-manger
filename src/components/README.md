# Components Directory

This directory contains the reusable UI and layout components that govern the user interface and user interaction logic of the Task Manager application.

## Table of Contents

- [About the Directory](#about-the-directory)
- [Component Hierarchy](#component-hierarchy)
- [Component Specifications and Interface Schema](#component-specifications-and-interface-schema)
- [Detailed Component Profiles](#detailed-component-profiles)

## About the Directory

The application adheres to a modular component architecture. Each component has a single responsibility, maintaining a clear separation between state controllers, form inputs, list renderers, and individual items.

## Component Hierarchy

The structural tree of the components is shown below:

```
TaskManager (State Owner)
├── AddTaskForm (Form Submission & Validation)
└── TaskList (Collection Loop)
    └── TaskItem (Individual Leaf View & Triggers)
```

## Component Specifications and Interface Schema

### Props and States Overview

| Component | State Variables | Props Received | Callback Methods Initiated |
| :--- | :--- | :--- | :--- |
| `TaskManager` | `tasks` (Array of objects) | None | `addTask`, `toggleTask`, `deleteTask` |
| `AddTaskForm` | `title` (string)<br>`priority` (string)<br>`error` (string) | `addTask` (function) | Parent callback `addTask(task)` on submit |
| `TaskList` | None | `tasks` (Array)<br>`toggleTask` (function)<br>`deleteTask` (function) | Propagates callbacks downward |
| `TaskItem` | None | `task` (object)<br>`toggleTask` (function)<br>`deleteTask` (function) | Triggers `toggleTask(id)` or `deleteTask(id)` |

---

## Detailed Component Profiles

### TaskManager.jsx

The central controller and state holder of the application.
- **State**: Declares `tasks` state initialized as an empty array `[]`.
- **Operations**:
  - `addTask(task)`: Appends a newly validated task object to the state array.
  - `toggleTask(id)`: Inverts the `completed` flag of the target task matching the given unique identifier.
  - `deleteTask(id)`: Filters out the target task object from the state array.
- **Calculations**: Computes dynamic statistics, including the total count of tasks and the count of completed tasks.

### AddTaskForm.jsx

Responsible for collecting user inputs and creating a task object.
- **State**:
  - `title`: Stores input text.
  - `priority`: Tracks the selected priority level (Low, Medium, High).
  - `error`: Stores input validation error messages.
- **Validation Rules**:
  - Checks that the title is not empty.
  - Verifies that the title is at least 3 characters long.
- **Execution**: On validation success, it compiles a task payload containing `id` (Date.now()), `title`, `priority`, and `completed: false` before calling the parent's `addTask` function.

### TaskList.jsx

A presentational layout container for rendering task lists.
- **Responsibility**: Iterates over the `tasks` array prop and returns a list of `TaskItem` elements.
- **Props**: Receives and passes action hooks down to leaf nodes to enable component action propagation.

### TaskItem.jsx

A leaf component displaying individual task properties and user controls.
- **Visuals**: Dynamically applies a `line-through` CSS style to the task's title if `completed` is true.
- **Controls**:
  - Toggles task completion by invoking `toggleTask(task.id)`. The button text dynamically switches between "Complete" and "Undo".
  - Deletes the task by invoking `deleteTask(task.id)`.
