## 🏡 **Makers BNB**

A full-stack application inspired by Airbnb where users can create an account, make listings, request bookings for other listings, and accept or deny requests on their own properties.

## 🚀 **Description**

Built in a week as an agile group project, we extended an existing codebase using Python, Flask, PostgreSQL, and Pytest. Collaborated through pair programming, TDD, daily standups, and a Trello Kanban board.

## **Features**

- Create account
- Login to account
- Create listings including dates available
- Make requests on properties
- Approve or deny requests on own properties
- Interactive calendar for booking dates

## **Tech Stack**

| Category | Technology |
|---|---|
| Language | Python 3 |
| Web Framework | Flask |
| Database | PostgreSQL |
| Testing | Pytest + Playwright |

## 🎥 **Demo**

Walk through of the owner and user journey(signup -> request booking -> list a space -> check dates 
available -> manage requests).

<video src="https://github.com/syed653/Makers_bnb/blob/main/demo.mp4?raw=true" controls="controls" style="max-width: 100%;"></video>

## 🛠️ Setup

```shell
# Set up the virtual environment
; python -m venv makersbnb-venv

# Activate the virtual environment
; source makersbnb-venv/bin/activate 

# Install dependencies
(makersbnb-venv); pip install -r requirements.txt

# Install the virtual browser we will use for testing
(makersbnb-venv); playwright install
# If you have problems with the above, contact your coach

# Create a test and development database
(makersbnb-venv); createdb YOUR_PROJECT_NAME
(makersbnb-venv); createdb YOUR_PROJECT_NAME_TEST

# Open lib/database_connection.py and change the database names
(makersbnb-venv); open lib/database_connection.py

# Run the tests (with extra logging)
(makersbnb-venv); pytest -sv

# Run the app
(makersbnb-venv); python3 app.py

# Now visit http://localhost:5001/ in your browser
```
## **🎟️ Trello Ticket Example**

<img src="https://github.com/syed653/Makers_bnb/raw/main/image.png" alt="Trello Ticket Example" width="600" />

## **📋 Project Highlightse**

* Collaborative agile delivery (pair programming)
* Automated unit and browser testing with Pytest and Playwright
* Built on and extended an existing codebase
* Relational PostgreSQL database linking users, listings, and bookings
* Dynamic booking calendar with date validation and approval workflows
