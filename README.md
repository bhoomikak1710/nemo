# Nemo – Lost and Found Management System

## Overview

Nemo is a web-based Lost and Found Management System designed to help people report, search for, and recover lost belongings. It provides a common platform where users can report items they have lost or found and connect with the people who may own them.

The application allows users to browse reported items, filter listings, submit claims, and manage their reports using a unique secret code. It also includes an administrative dashboard for managing item records.

## Technologies Used

- **Python:** Backend programming language.
- **Flask:** Web framework used to build the application.
- **SQLite:** Database used to store item reports and claims.
- **HTML:** Used to structure web pages.
- **CSS:** Used for styling and layout.
- **Jinja2:** Template engine used to display dynamic content.

## Features

### 1. Lost Item Reporting
Users can submit reports about items they have lost by providing the item name, category, location, date, description, and contact information.

### 2. Found Item Reporting
Users can report belongings they have found so that their owners can identify and claim them.

### 3. Item Categories
Items are organized into categories such as:
- Electronics
- ID and Cards
- Keys
- Books and Notes
- Bags
- Clothing
- Other

### 4. Search and Filtering
Users can search for items using keywords and filter reports based on item type and category.

### 5. Possible Matches
Nemo identifies possible matches between lost and found reports using common keywords from item titles and descriptions, along with matching locations.

### 6. Claim Submission
Users can submit their name, contact information, and a message when they believe an item belongs to them or when they have information about a reported item.

### 7. Secret Code Management
When a user submits an item report, the application generates a unique secret code. The code allows the original reporter to access messages submitted for that item and manage its status.

### 8. Mark Item as Returned
The original reporter can mark an item as returned using the secret code. Returned items are removed from active listings.

### 9. Admin Dashboard
The administrative dashboard allows the administrator to view reported items, check claim counts, delete item records, and access item information.

### 10. Admin Authentication
Administrative functionality is protected by a PIN-based login system.

### 11. CSV Export
Administrators can download item records in CSV format for further reference and record management.

### 12. JSON API
The application provides an endpoint to retrieve publicly available item information in JSON format.

## Prerequisites

Before installing Nemo, ensure that the following software is available on your system:

- Python 3.9 or newer
- pip (Python package installer)
- Git
- A modern web browser

## Installation and Setup

Follow these steps to download and run the application locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/bhoomikak1710/nemo.git
```

### Step 2: Navigate to the Project Directory

```bash
cd nemo
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment Variables

Create a `.env` file in the root directory by copying `.env.example`.

For Windows:

```bash
copy .env.example .env
```

For macOS/Linux:

```bash
cp .env.example .env
```

Open the `.env` file and configure the required values.

Example:

```env
SECRET_KEY=replace-with-a-secure-random-secret
ADMIN_PIN=1234
PORT=5050
HIDE_AFTER_DAYS=30
```

### Step 7: Initialize the Database

To create the SQLite database and load sample records, execute:

```bash
python setup_db.py --sample
```

To create an empty database without sample records, execute:

```bash
python setup_db.py
```

Note: The database setup script should only be run when creating a new database. To recreate an existing database, use the `--reset` option. This deletes the existing database and its records.

## Environment Settings

The application uses environment variables stored in the `.env` file.

| Variable | Description | Default |
|---|---|---|
| SECRET_KEY | Secret key used by Flask for session security. | Required |
| ADMIN_PIN | PIN used to authenticate the administrator. | Required |
| PORT | Port on which the Flask application runs. | 5050 |
| HIDE_AFTER_DAYS | Number of days after which older reports are hidden from active listings. | 30 |

**Important:** The `SECRET_KEY` and `ADMIN_PIN` values must be configured before starting the application. Keep the `.env` file private and do not commit it to the repository.

## Running the Application

After completing the installation and configuration steps, start the application using:

```bash
python run.py
```

Once the Flask development server starts, open the following address in your browser:

```text
http://127.0.0.1:5050
```

The Nemo home page will display the available lost and found reports.

To access the administrative login page, visit:

```text
http://127.0.0.1:5050/admin/login
```

Enter the PIN configured in your `.env` file to access the administrative dashboard.

## Project Structure

```text
nemo/
│
├── app/
│   ├── __init__.py
│   ├── admin.py
│   ├── db.py
│   ├── items.py
│   ├── matcher.py
│   ├── schema.sql
│   │
│   ├── templates/
│   │   ├── _card.html
│   │   ├── admin.html
│   │   ├── admin_login.html
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── item.html
│   │   ├── manage.html
│   │   ├── report.html
│   │   └── reported.html
│   │
│   └── static/
│       └── style.css
│
├── data/
│   └── sample_items.csv
│
├── tests/
│   └── test_app.py
│
├── .env.example
├── .gitignore
├── LICENSE
├── requirements.txt
├── run.py
├── setup_db.py
└── README.md
```

### Important Files and Directories

- **app/__init__.py:** Initializes the Flask application, loads configuration, and registers application routes.
- **app/items.py:** Handles item reporting, listing, searching, filtering, claims, and item management.
- **app/admin.py:** Implements administrator login, dashboard operations, item deletion, and CSV export.
- **app/db.py:** Handles SQLite database connections, table initialization, and item insertion.
- **app/matcher.py:** Implements the logic for identifying possible matches between lost and found items.
- **app/schema.sql:** Contains the SQL definitions for the database tables.
- **app/templates/:** Contains the HTML templates used to render the application pages.
- **app/static/style.css:** Contains the styling rules for the user interface.
- **data/sample_items.csv:** Contains sample records used to populate the database.
- **tests/test_app.py:** Contains automated tests for the application.
- **setup_db.py:** Creates and initializes the database and optionally loads sample records.
- **run.py:** Loads the environment configuration and starts the Flask application.
- **requirements.txt:** Lists the Python packages required by the application.
- **.env.example:** Provides an example of the environment variables required to run Nemo.

## API Information

Nemo provides a JSON API endpoint for retrieving publicly available item information.

### GET /api/items

Returns a JSON list of active lost and found item reports.

**Supported Query Parameters:**

| Parameter | Description |
|---|---|
| kind | Filters reports by `lost` or `found`. |
| category | Filters reports by item category. |
| q | Searches item titles, descriptions, and locations using a keyword. |

Example requests:

```text
http://127.0.0.1:5050/api/items
http://127.0.0.1:5050/api/items?kind=lost
http://127.0.0.1:5050/api/items?category=Electronics
http://127.0.0.1:5050/api/items?q=phone
```

The API returns public item information in JSON format and does not expose private contact details or secret codes.

## Database

Nemo uses SQLite for local data storage.

The database contains two main tables:

- **items:** Stores item details, including type, title, category, location, description, contact information, secret code, and return status.
- **claims:** Stores messages submitted by users regarding reported items, including their name, contact information, and message.

The database file `nemo.db` is created in the project's root directory during database initialization.

## Testing

The project includes automated tests located in the `tests/` directory.

To execute the tests, run:

```bash
python -m unittest discover -s tests -v
```

The tests cover application functionality such as item reporting, validation, possible matching, claims, administrative authentication, and API responses.

## Screenshots

Screenshots of the application running locally:

### Home Page

![Nemo Home Page](screenshots/nemo-home.png)

### Item Reporting

![Nemo Item Reporting](screenshots/report-item.png)

### Possible Matches

![Nemo Possible Matches](screenshots/possible-matches.png)

### Admin Dashboard

![Nemo Admin Dashboard](screenshots/admin-dashboard.png)

## License

This project is distributed under the Apache License 2.0. Refer to the `LICENSE` file in the repository for the complete license terms.