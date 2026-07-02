# Patient Management System API

A REST API built with FastAPI to manage hospital patient records.

## Features
- Add, view, update and delete patients
- Auto BMI and health verdict calculation
- Sort patients by height, weight or BMI
- Data stored in JSON file

## Tech Stack
- Python
- FastAPI
- Pydantic

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | / | Welcome message |
| GET | /view | All patients |
| GET | /patient/{id} | Single patient |
| GET | /sort | Sort patients |
| POST | /create | Add patient |
| PUT | /edit/{id} | Update patient |
| DELETE | /delete/{id} | Delete patient |

## Run Locally
```bash
uvicorn main:app --reload
```