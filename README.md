# Expense Tracker

A Flask-based web application for managing personal expenses. Users can create
accounts, record expenses, view their expense history, and filter expenses by
category and date.

## 🎥 Video Demo

[Watch the Demo](https://youtu.be/cn8637Cfev4?si=Vrtj3kVRmiqTbup6)

## 📸 Screenshots

### Login
![Login](Screenshots/login.png)

### Register
![Register](Screenshots/register.png)

### Add Expense
![Add Expense](Screenshots/insert_expense.png)

### Expense History
![Expense History](Screenshots/expense_history.png)

### Expense Filter
![Expense Filter](Screenshots/expense_filter.png)

## Features

- User registration, login, and logout
- Add expenses with category, description, and date
- View expense history with total expenditure
- Filter expenses by category, day, month, or year
- Support for multiple filter combinations
- Frontend and backend validation
- Dynamic flash messages
- Responsive interface

## Technologies

- **Backend:** Python, Flask
- **Database:** SQLite3
- **Frontend:** HTML5, CSS3, Bootstrap 5
- **Templating:** Jinja2
- **Sessions:** Flask-Session

## Project Structure

```text
expense_tracker/
├── Screenshots/
├── static/
├── templates/
├── app.py
├── helpers.py
├── Procfile
├── requirements.txt
└── README.md