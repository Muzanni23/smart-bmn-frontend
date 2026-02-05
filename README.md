# Frontend Service

This directory is reserved for the React/Next.js frontend application.

## Setup Instructions

Since Node.js was not available during the initial refactoring, this folder was created as a placeholder.
To initialize the frontend, please follow these steps once **Node.js** is installed:

1.  Open a terminal in this directory:
    ```bash
    cd frontend
    ```
2.  Initialize the project (select React or Next.js):
    ```bash
    npx create-next-app@latest .
    # OR
    npm create vite@latest .
    ```
3.  Install dependencies:
    ```bash
    npm install axios
    ```
4.  Start the development server:
    ```bash
    npm run dev
    ```

## Architecture
This Frontend will communicate with the Backend API running on `http://localhost:5000` (default Flask port).
