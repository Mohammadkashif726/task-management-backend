# Full Stack Developer Assessment – Mohammad Kashif

**Detailed Assessment – Full Stack Developer – Mohammad Kashif**

This project implements a complete task management system with Laravel (backend) and React + traditional Redux (frontend), strictly following the assessment requirements.

## Technologies Used

**Backend**
- Laravel 10
- Eloquent ORM
- MySQL (or any supported DB)
- PHP 8.1+


## Functional Requirements Met

### Domain Model & Relationships
- Client has many Projects
- Project belongs to Client
- Project has many Tasks
- Task belongs to Project
- Task belongs to User (assignee)

### Backend (Laravel)
- API Endpoints (all minimum required):
  - GET /clients → list of clients with nested projects
  - GET /clients/{id} → single client with nested projects & tasks
  - POST /projects → create project under specific client
  - POST /tasks → create task under project & assign to user
  - PATCH /tasks/{id} → update task status (todo, doing, done)

- Accessors (mandatory):
  - Task: `is_overdue` → true if due_date is past

- Mutators (mandatory):
  - Task status → forced to lowercase + trimmed on set

- Eager loading → `with('projects.tasks.user')` → no N+1 queries

## Setup Instructions

### Prerequisites
- PHP ^8.1
- Composer
- Node.js & npm
- MySQL (or any Laravel-supported DB)

### Backend Setup (Laravel)

1. Clone the repository

2. To populate the database with realistic demo data (clients, projects, tasks):

php artisan db:seed --class=ProjectManagementSeeder