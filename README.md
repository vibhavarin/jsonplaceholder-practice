# jsonplaceholder-practice
# JSONPlaceholder API Automation Practice
[![Run Postman API Tests](https://github.com/vibhavarin/jsonplaceholder-practice/actions/workflows/main.yml/badge.svg)](https://github.com/vibhavarin/jsonplaceholder-practice/actions/workflows/main.yml)
Automated API test suite built with **Postman** and executed continuously via **Newman** and **GitHub Actions**.

## What This Project Tests
* **CRUD Operations:** Automated `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` requests against REST endpoints.
* **Assertions:** Validates HTTP status codes (`200 OK`, `201 Created`), response structure, and response times (`< 1000ms`).
* **CI/CD Integration:** Automatically runs on every push to `main` (simulating pre-production smoke testing).
