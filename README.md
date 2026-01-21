# Streamline Task

> Frictionless project management for focused teams.

Streamline Task is a minimalist, full-stack Kanban board designed to help you visualize work without the clutter. Built with modern web standards, it offers a snappy, persistent, and intuitive experience for managing tasks.

## Tech Stack

*   **Framework:** TanStack Start (React + SSR)
*   **Language:** TypeScript
*   **Database:** SQLite
*   **ORM:** Drizzle ORM
*   **Styling:** Tailwind CSS
*   **State/Data:** TanStack Query
*   **Drag & Drop:** dnd-kit

## Features

*   **Kanban Workflow:** Organize tasks into To Do, In Progress, and Done.
*   **Drag & Drop:** Intuitive interface for moving tasks between stages.
*   **Instant Sync:** Server Functions provide seamless data persistence.
*   **Optimistic UI:** Interactions feel instant with zero network latency lag.
*   **Responsive:** Works great on desktop and mobile devices.

## Getting Started

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd streamline-task
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Setup Database**
    ```bash
    npm run db:push
    ```

4.  **Run the development server**
    ```bash
    npm run dev
    ```

5.  Open [http://localhost:3000](http://localhost:3000) to view the app.

## Documentation

*   See [TASKLIST.md](./TASKLIST.md) for the development roadmap.
*   See [LEARNINGS.md](./LEARNINGS.md) for architectural decisions and notes.
*   See [.dev0/RULES.md](./.dev0/RULES.md) for coding standards.