# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Project Initialization & Configuration**
  Initialize a new TanStack Start project. Configure Tailwind CSS for styling. Set up the basic file structure and ensure the development server runs correctly.

- [ ] ⏳ **Database Setup & Schema Definition**
  Set up SQLite and Drizzle ORM. Define the database schema for 'tasks' including fields for id, title, description, status (todo, in-progress, done), and createdAt. Generate and run the initial migration.

## Phase 2

- [ ] ⏳ **Implement Server Functions (CRUD)**
  Create TanStack Start Server Functions to handle database operations: `getTasks`, `createTask`, `updateTask` (including status changes), and `deleteTask`. Ensure proper type safety with Zod validators.

- [ ] ⏳ **Create Application Layout & Header**
  Build the main application shell using a root layout. Include a responsive header with the application title. Set up the main content area container.

- [ ] ⏳ **Task Card Component**
  Create a reusable UI component for a single task. It should display the title and a truncated description. Include a delete button and a visual indicator for priority or status. Use dummy data for now.

- [ ] ⏳ **Kanban Board Structure**
  Implement the main board layout with three columns: To Do, In Progress, and Done. Ensure columns are responsive (stack on mobile, row on desktop).

- [ ] ⏳ **Connect Data to UI**
  Use `useSuspenseQuery` or the loader pattern in TanStack Start to fetch tasks using the `getTasks` server function. Render the Task Cards into their respective columns based on status.

- [ ] ⏳ **Implement Task Creation**
  Create a 'New Task' form/modal. Wire it to the `createTask` server function. Implement cache invalidation to refresh the board immediately after creation.

## Phase 3

- [ ] ⏳ **Drag and Drop Implementation**
  Integrate `@dnd-kit/core` to allow dragging tasks between columns. Handle the `onDragEnd` event to trigger the `updateTask` server function with the new status.

- [ ] ⏳ **Optimistic UI Updates**
  Enhance the Drag and Drop and Create Task flows with optimistic updates. The UI should reflect the change immediately before the server confirms, rolling back on error.

- [ ] ⏳ **Task Editing & Details View**
  Allow clicking a task card to open a modal or inline edit view. Allow updating the title and description. Wire to `updateTask`.

## Phase 4

- [ ] ⏳ **UI Polish & Animations**
  Add smooth transitions for drag operations using `@dnd-kit/sortable` animations or Framer Motion. Style the scrollbars and empty states for columns.

- [ ] ⏳ **Error Handling & Validation**
  Implement toast notifications for success/error states. Ensure form validation prevents empty tasks from being created.

## Phase 5

- [ ] ⏳ **Documentation & Cleanup**
  Write the final README.md. Remove any console logs or temporary styles. Ensure code formatting is consistent.

---

_Last updated by dev0 automation_
