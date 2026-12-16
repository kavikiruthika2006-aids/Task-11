# Task 11 – Security Review of AI Code

## 🔐 Project Overview

This project demonstrates how AI-generated login backend code can contain security vulnerabilities and why manual security reviews are essential in software development.

A basic authentication system is developed using **Python, Flask, SQLite, Werkzeug, and Pytest**. Initially, an intentionally vulnerable login application is created to understand common security issues. Later, the vulnerabilities are identified and fixed by implementing secure coding practices.

The main goal is to understand the importance of reviewing, testing, and securing AI-generated code before using it in real-world applications.

## 🎯 Objectives

- Generate a basic login and registration backend using AI.
- Identify common security vulnerabilities in AI-generated code.
- Understand the risks of insecure authentication systems.
- Implement secure coding practices.
- Test the application using Pytest.
- Compare vulnerable and secure implementations.
- Understand why AI-generated code requires manual security review.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| SQLite | Database management |
| Werkzeug | Password hashing and verification |
| Pytest | Security and functionality testing |
| HTML / JSON | Request and response handling |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
Task_11_Security_Review_Of_AI_Code/
│
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── learning_notes.md
├── ai_usage.md
│
├── app/
│   ├── vulnerable_app.py
│   ├── secure_app.py
│   ├── database.py
│   └── validation.py
│
├── tests/
│   ├── test_authentication.py
│   └── test_security.py
│
└── docs/
    ├── security_review.md
    ├── vulnerability_comparison.md
    └── security_fixes.md
```

## ⚠️ Security Vulnerabilities Identified

The following vulnerabilities are demonstrated in the intentionally vulnerable application.

### 1. SQL Injection
- Unsafe SQL queries can allow attackers to manipulate database operations.
- Malicious input may bypass authentication or access unauthorized information.
- **Solution:** Use parameterized SQL queries.

### 2. Plain-text Password Storage
- Storing passwords as readable text exposes user credentials.
- Anyone accessing the database could read the passwords.
- **Solution:** Use Werkzeug password hashing functions.

### 3. Missing Input Validation
- Accepting unexpected or invalid inputs can cause application errors and security issues.
- **Solution:** Validate usernames, passwords, and request data.

### 4. Weak Authentication
- Improper authentication checks can allow unauthorized users to access protected resources.
- **Solution:** Implement proper password verification and session-based authentication.

### 5. Error Information Leakage
- Displaying internal errors can expose database information and application details.
- **Solution:** Return safe error messages without revealing sensitive internal information.

## 🛡️ Security Improvements Implemented

The secure application includes the following improvements:

- Parameterized SQL queries to prevent SQL injection.
- Werkzeug password hashing using `generate_password_hash()`.
- Password verification using `check_password_hash()`.
- Input validation for registration and login.
- Safe error handling.
- Secure session configuration.
- Environment-based secret key configuration.
- Authentication checks for protected routes.
- Logout functionality to clear authenticated sessions.

**Important:** The vulnerable application is included only for educational demonstrations. It must never be deployed as a public-facing service.

## 📊 Before and After Security Comparison

| Vulnerability | Before (Insecure) | After (Secure) |
|---|---|---|
| SQL Injection | Unsafe SQL queries | Parameterized queries |
| Password Storage | Plain-text passwords | Werkzeug password hashing |
| Input Validation | No proper validation | Input validation |
| Authentication | Weak authentication checks | Session-based authentication |
| Error Handling | Exposes internal details | Safe error responses |
| Secret Management | Hardcoded secret risk | Environment-based secrets |

## ⚙️ Installation Instructions

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd Task_11_Security_Review_Of_AI_Code
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Use a dummy development secret key. Never commit real secret keys or credentials to GitHub.

### Step 6: Run the Secure Application

```bash
python -m app.secure_app
```

The Flask application will start locally.

## 🧪 Testing the Application

This project uses Pytest to verify authentication and security functionality.

Run all tests:

```bash
pytest -v
```

### Test Cases

| Test Case | Expected Result |
|---|---|
| Successful Registration | User registered successfully |
| Duplicate Registration | Registration rejected |
| Successful Login | Authentication successful |
| Incorrect Password | Login rejected |
| Invalid Input | Validation error returned |
| SQL Injection Attempt | Malicious input rejected |
| Password Hash Storage | Password stored as a hash |
| Unauthorized Access | Access denied |

### Test Results

Test results should be updated after executing the test suite.

Example format:

```text
============================= test session starts =============================
tests/test_authentication.py
tests/test_security.py

[Actual test results go here]

============================== test session ends ==============================
```

## 🔍 Before and After Implementation

### Before – Vulnerable Application
- Uses unsafe SQL query construction.
- Stores passwords in plain text.
- Accepts insufficiently validated inputs.
- Has weak authentication mechanisms.
- May expose internal error details.

### After – Secure Application
- Uses parameterized database queries.
- Stores password hashes instead of readable passwords.
- Validates user inputs.
- Implements secure authentication and session handling.
- Uses safe error responses.
- Loads secret configuration from environment variables.

## 📚 What I Learned

Through this project, I learned:

1. How to develop a login and registration backend using Flask.
2. How SQL injection vulnerabilities occur.
3. Why plain-text password storage is dangerous.
4. How to implement password hashing using Werkzeug.
5. How to validate user inputs.
6. How to implement authentication and session management.
7. How to test security functionality using Pytest.
8. How to identify and fix vulnerabilities in AI-generated code.
9. Why manual code review is important in software development.

## 🤖 AI Usage Disclosure

AI tools were used to assist with generating the initial login backend, identifying potential vulnerabilities, suggesting secure coding improvements, and preparing project documentation.

The generated code was reviewed, modified, and tested to understand the security risks and verify the implemented improvements.

AI-generated code should not be blindly trusted because it may contain incorrect logic, insecure database operations, weak authentication, or other vulnerabilities.

**Manual security review and proper testing are essential before using AI-generated code in real-world applications.**

## 🔒 Security Disclaimer

This project is developed strictly for educational purposes.

- Use dummy accounts only.
- Never use real passwords or personal information.
- Never commit API keys, secret
