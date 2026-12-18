# teamstorm-task-manager.
Flask and MySQL task management system with Admin and Employee portals.
# TeamStorm (LAKSH) - Task Management System

A full-stack task management web application built with Flask and MySQL. It has separate Admin and Employee portals with role-based access, task assignment, proof submission and admin review.

## Features

- Employee registration with admin approval
- Role-based login (Admin and Employee portals)
- Forced password change on first login
- Task assignment with priority levels and due dates
- Proof submission with images, files and video links
- Admin review: accept, partial-accept or reject, with written feedback and a 0-10 marking scale
- Daily progress tracking and reports
- Profile picture upload
- Responsive, animated interface built with pure HTML5 and CSS3 (no JavaScript)

## Tech Stack

- **Backend:** Python, Flask, Jinja2
- **Database:** MySQL (flask_mysqldb), 4 tables
- **Frontend:** HTML5, CSS3
- **Tools:** PyCharm, Git, XAMPP

## How to Run

1. Install Python and XAMPP, then start the MySQL service in XAMPP.
2. Create a database and import `database.sql`.
3. Install the packages: `pip install -r requirements.txt`
4. Add your own MySQL username and password in the config section of `app.py`.
5. Run the app: `python app.py`
6. Open `http://127.0.0.1:5000` in your browser.

## What I Learned

- Designing a relational database and fixing schema issues with `ALTER TABLE`
- Building role-based access control in Flask
- Backing up a database with `mysqldump`
- Solving environment problems such as XAMPP port conflicts and Flask-MySQL connector errors

## Author

Sanyogita Khedkar
LinkedIn: https://www.linkedin.com/in/sanyogita-khedkar-518475291
