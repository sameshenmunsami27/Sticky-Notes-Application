# Sticky-Notes-Application
A simple sticky notes application

Project Overview
The Sticky Notes Application is a lightweight, web-based productivity tool developed using the Django framework. It allows users to manage digital sticky notes with full CRUD (Create, Read, Update, Delete) capabilities. A key feature of the application is the Board System, which allows notes to be categorized into specific groups such as "Work," "Homework", "General" "Urgent Tasks" for better organization.

Main Features:

Sticky Note Management: Create, edit, save and delete notes easily.

Relational Categorization: Assign notes to specific "Boards" using a relational database structure.

Built-in Search: Filter notes instantly by title or content using the search bar.

Responsive UI: A clean, grid-based layout optimized for easy reading.

Portable Database: Uses SQLite for zero-configuration data persistence.


Dependencies
This project requires the following specific versions as listed in requirements.txt:

Python 3.x

Django 6.0.1

asgiref 3.11.0

sqlparse 0.5.5

tzdata 2025.3

SQLite (Built-in with Python)

Installation Instructions
Follow these steps to set up the project locally on your machine:

Clone the Repository:

Bash
git clone <your-repository-url>
cd sticky-notes-app
Set Up a Virtual Environment:

Bash
python -m venv venv
# Activate on Windows:
venv\Scripts\activate
Install Dependencies:

Bash
pip install -r requirements.txt
Database Configuration:
The project is pre-configured to use SQLite. No external database server (like MySQL or PostgreSQL) is required. The database file (db.sqlite3) will be managed automatically by Django in the project root.

Running the Project
Apply Migrations:
Create the database schema and tables based on the models.

Bash
python manage.py makemigrations
python manage.py migrate
Create a Superuser:
(Required to access the admin panel and create your Boards)

Bash
python manage.py createsuperuser
Start the Development Server:

Bash
python manage.py runserver
Access the app at http://127.0.0.1:8000.

Usage Instructions
Setting up Boards: Log in to the Django Admin (http://127.0.0.1:8000/admin) and create at least one Board (e.g., "Personal Tasks").

Creating a Note: Click the + Create New Note button on the homepage, enter your details, and select a Board from the dropdown menu.

Searching: Use the search area at the top of the homepage to filter your notes by keyword.

Categorization: Each sticky note will display its assigned Board name at the bottom of the card.

Additional Notes
Environment: Ensure you are running these commands within the activated virtual environment.

Database Persistence: Since SQLite is used, the db.sqlite3 file contains all your data. Do not delete this file unless you wish to reset the application.

Troubleshooting: If the Board name does not appear correctly on the note cards, verify that the __str__ method in your Board model is correctly returning self.title.
