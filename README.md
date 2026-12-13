# CampusFix – Campus Issue Reporting and Tracking System

CampusFix is a web application that helps students report campus maintenance issues and track their progress. Students can submit complaints with a category, location, and photo, then use a tracking ID to check the status. Department staff and administrators can manage and monitor reported issues.

## Problem

Campus problems such as broken lights, water supply faults, and Wi-Fi issues are often reported verbally or through paper forms. Complaints can get lost, students may not know whether action has been taken, and administrators may lack a clear view of unresolved issues.

CampusFix provides a centralized reporting and tracking workflow.

## Features

- Submit campus issues with category, location, and photo.
- Generate a tracking ID for submitted issues.
- Track issue status.
- Maintain a timestamped history of status changes.
- Record the staff member responsible for each status change.
- Role-based access for students, department staff, and administrators.
- Automatically assign issues to the relevant department.
- Flag overdue unresolved complaints.
- Filterable admin dashboard by department, status, and date.

## Technology Stack

- **Language:** Python
- **Backend:** Django
- **Database:** PostgreSQL
- **Frontend:** HTML and CSS
- **Version control:** Git and GitHub

## How It Works

1. A student submits an issue with its category, location, and an optional photo.
2. The application creates a tracking ID for the complaint.
3. The issue is assigned to the appropriate department.
4. Department staff review and update the issue.
5. Each status change is saved with a timestamp and the responsible staff member.
6. Students use the tracking ID to follow progress.
7. Administrators monitor complaints using filters and an overdue-issues view.

## Architecture Overview

```text
             STUDENT
                |
                v
         Django Web App
                |
                v
          Issue Submission
                |
                v
       Department Assignment
                |
                v
          PostgreSQL
                |
        +-------+-------+
        |               |
        v               v
 Department Staff    Administrator
        |               |
        v               v
  Status Updates    Admin Dashboard
        |               |
        +-------+-------+
                |
                v
       Timestamped Status History
                |
                v
        Student Issue Tracking
```

## Database Design

The project profile identifies the following core entities:

| Entity | Purpose |
|---|---|
| Users | Stores user accounts and roles |
| Issues | Stores submitted campus complaints |
| Departments | Stores campus departments |
| Status History | Records each issue status change, timestamp, and responsible staff member |

## Repository Structure

The following is a suggested Django structure. Update it to match the actual project.

```text
CampusFix/
├── campusfix/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── issues/
│   ├── migrations/
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   └── admin.py
├── templates/
├── static/
│   ├── css/
│   └── images/
├── manage.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/CampusFix-Campus-Issue-Tracker.git
cd CampusFix-Campus-Issue-Tracker
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the database

Create a PostgreSQL database and configure the connection using the environment variables expected by the Django settings.

Do not commit database passwords or secret keys.

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Run the development server

```bash
python manage.py runserver
```

Open the local development address shown by Django in your browser.

> **Implementation note:** Confirm the Django project and app names, dependency list, database settings, media upload configuration, and environment-variable names against the actual source code before publishing these instructions as final.

## Future Improvements

- Email or in-app notifications for status changes.
- Issue priority and severity levels.
- SLA tracking for departments.
- Analytics on recurring campus problems.
- Mobile-friendly issue submission.
- Map-based visualization of reported issues.

