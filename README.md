# Secure Authentication API

## Project Overview
A REST API developed using Python and Flask that provides secure user authentication using JSON Web Tokens (JWT).

## Technologies Used
- Python
- Flask
- PyJWT
- REST API

## Features
- User login authentication
- JWT token generation
- Protected profile endpoint
- Token validation
- Error handling for missing and invalid tokens
- Invalid username and password handling

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check API status |
| POST | `/login` | Authenticate user and generate JWT |
| GET | `/profile` | Access protected user profile |

## Demo Login
- Username: `admin`
- Password: `admin123`

## Installation

```bash
pip install -r requirements.txt
```

## Run the Application

```bash
python app.py
```

API runs at `http://127.0.0.1:5000/`.

## Security Test Results

- Valid login – Passed
- JWT token generation – Passed
- Protected endpoint access – Passed
- Missing token – Passed
- Invalid password – Passed
- Invalid token – Passed

## Conclusion
The project demonstrates JWT-based authentication, protected API access, and error handling using Python Flask.