# Laravel Task Manager Application

A simple task manager built with Laravel 12 and Bootstrap 4.

## Overview

This application implements a task manager with task creation, editing, deletion, status toggling, filtering, search, pagination, and drag-and-drop reordering. The UI uses Bootstrap 4 styles and local frontend assets.

## Assumptions

- The environment is running PHP 8.2+ with Composer installed.
- A MySQL database is available for local development.
- If MySQL is unavailable, the app also supports SQLite by switching the `.env` database driver.

## Features

- Create tasks with title, description, and status.
- Edit and delete tasks with validation.
- Toggle task status between Pending and Completed.
- Search tasks by title and filter by status.
- Paginate task results.
- Drag-and-drop task reordering with persistence.
- Local Bootstrap assets included in `public/css` and `public/js` so the UI renders without external CDN dependency.

## Project Structure

- `app/Models/Task.php` - Eloquent model.
- `app/Http/Controllers/TaskController.php` - CRUD controller, status toggle, reorder endpoint.
- `database/migrations/0001_01_01_000003_create_tasks_table.php` - Tasks table migration.
- `database/migrations/0001_01_01_000004_add_sort_order_to_tasks_table.php` - Reorder field migration.
- `resources/views/layouts/app.blade.php` - Main Bootstrap layout.
- `resources/views/tasks/index.blade.php` - Task list, search, and create UI.
- `resources/views/tasks/edit.blade.php` - Task edit form.
- `resources/views/tasks/partials/form.blade.php` - Shared form partial.
- `resources/views/tasks/partials/reorder-script.blade.php` - Sortable reorder script.
- `routes/web.php` - Task routes.

## Setup Instructions

1. Install PHP dependencies:
   ```bash
   composer install
   ```
2. (Optional) Install Node dependencies if you want to build or extend frontend tooling:
   ```bash
   npm install
   ```
3. Copy the environment file:
   ```bash
   copy .env.example .env
   ```
4. Configure the database in `.env`.

### MySQL (recommended)

- Set:
  ```env
  DB_CONNECTION=mysql
  DB_HOST=127.0.0.1
  DB_PORT=3306
  DB_DATABASE=task_manager_application
  DB_USERNAME=root
  DB_PASSWORD=
  ```
- Create the database manually in MySQL.

### SQLite fallback

- Set:
  ```env
  DB_CONNECTION=sqlite
  DB_DATABASE=database/database.sqlite
  ```
- Create the file if needed:
  ```bash
  type NUL > database\database.sqlite
  ```

5. Generate the application key:
   ```bash
   php artisan key:generate
   ```
6. Run database migrations:
   ```bash
   php artisan migrate
   ```

## Run Locally

Start the Laravel server:

```bash
php artisan serve --host=127.0.0.1 --port=8000
```

Open the app at `http://127.0.0.1:8000`.

## Bonus Features

- Drag-and-drop task reordering using Sortable.js.
- Local Bootstrap and Sortable assets served from `public/css` and `public/js`.
- Status toggle button for quick Pending/Completed updates.
- Search and status filter on the task list.

## Repository Link

This local repository does not currently have a Git remote configured. Add a remote and push to GitHub, GitLab, or Bitbucket before submitting.
# Task_Manager_Application
