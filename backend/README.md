# Expense Tracker API

A RESTful Expense Tracker API built using **FastAPI**, **Python**, and **Pandas**. This project allows users to manage their daily expenses, store expense records in a CSV file, and analyze spending patterns.

## Features

- Create a new expense
- View all expenses
- View a specific expense by ID
- Update an existing expense
- Delete an expense
- Validate expense data using Pydantic
- Store expense records in a CSV file
- Analyze expenses using Pandas and NumPy

## Tech Stack

- **Python** – Backend programming language
- **FastAPI** – REST API framework
- **Pydantic** – Data validation
- **Pandas** – CSV handling and data analysis
- **NumPy** – Numerical calculations
- **Uvicorn** – ASGI server
- **Pytest** – Testing

## Project Structure

```text
expenseFastapiBackend/
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── services.py
│   │   ├── analytics.py
│   │   ├── utils.py
│   │   └── config.py
│   │
│   ├── data/
│   │   └── expenses.csv
│   │
│   ├── tests/
│   │   └── test_api.py
│   │
│   └── requirements.txt
│
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd expenseFastapiBackend
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

### 3. Activate the virtual environment

For Linux/macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r backend/requirements.txt
```

### 5. Run the application

```bash
cd backend
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## API Documentation

FastAPI automatically generates interactive API documentation.

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/expenses` | Create an expense |
| GET | `/expenses` | Get all expenses |
| GET | `/expenses/{id}` | Get an expense by ID |
| PUT | `/expenses/{id}` | Update an expense |
| DELETE | `/expenses/{id}` | Delete an expense |

*Note: These endpoints describe the planned CRUD API; adjust them if your implementation uses different paths.*

## Example Expense Data

```json
{
  "title": "Lunch",
  "amount": 150,
  "category": "Food",
  "date": "2026-11-25",
  "notes": "Lunch with friends"
}
```

## Running Tests

From the `backend` directory, run:

```bash
pytest
```

## Future Improvements

- Integrate SQLite database
- Add user authentication using JWT
- Add monthly and category-wise expense reports
- Add Docker support
- Deploy the API to a cloud platform

## Learning Goals

This project demonstrates practical knowledge of:

- REST API development
- FastAPI routing
- Pydantic validation
- CRUD operations
- CSV file handling
- Data analysis using Pandas and NumPy
- API testing using Pytest

## Author

Developed as a Python Backend Development Project.