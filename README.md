ABOUT THE PROJECT : 

A Django web application built with Python and PostgreSQL, designed to help students make data‑driven academic decisions. Features four data‑powered models accessible via the Admin Panel:

Course Prediction – Predicts potential grades and suggests courses from Hard, Medium, and Easy categories based on past student performance.

Instructor Recommendation – Suggests lecturers most likely to help achieve a target score for a chosen course.

Course Recommendation – Recommends future courses based on strong past performance in two subjects.

Dropout Risk Analysis – Clusters students by academic risk level to support early intervention.

Check  Here for the screenshots of the project
[Home Page](screenshots\HomePage.pdf)  
[Landing Page](screenshots/LandingPage.pdf)  
[Dashboard Page](screenshots/DashboardPage.pdf)  

[Course Prediction](screenshots\AdminPanel(Models)\CoursePrediction.pdf)  
[Course Recommendation](screenshots\AdminPanel(Models)\CourseRecommendation.pdf)  
[Instructor Recommendation](screenshots\AdminPanel(Models)\DashboardPage.pdf)  
[Dropout Risk](screenshots\AdminPanel(Models)\DropOutRisk.pdf)  

# Django Project Setup Guide

This guide explains how to set up and run the Django project from a ZIP file, including virtual environment setup, database import, and running the server.

## Requirements
- Python 3.x
- PostgreSQL
- Visual Studio Code (or any IDE)

## Steps to Run the Project

### 1. Extract the ZIP File
Extract the downloaded project ZIP into a folder.

### 2. Open in VS Code
Open the extracted folder in Visual Studio Code.

### 3. Create a Virtual Environment
#### Windows:
```bash
python -m venv academic_env
```

#### macOS/Linux:
```bash
python3 -m venv academic_env
```

### 4. Activate the Virtual Environment
#### Windows:
```bash
academic_env\Scripts\activate
```

#### macOS/Linux:
```bash
source academic_env/bin/activate
```

### 5. Install Dependencies
```bash
pip install -r requirements.txt
```

### 6. Set Up PostgreSQL Database

#### Option A: Using pgAdmin
1. Open pgAdmin and create a new database.
2. Right-click the database → Query Tool → Open the provided `.sql` file.
3. Click Execute (lightning icon) to import the data.

#### Option B: Using Command Line
```bash
psql -U postgres -d your_database_name -f "path/to/your/file.sql"
```

### 7. Run Migrations
```bash
python manage.py makemigrations
python manage.py migrate
```


### 8. Start the Django Server
```bash
python manage.py runserver
```

Visit: http://127.0.0.1:8000/
