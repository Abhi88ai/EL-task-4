# EL-task-4
# Flask REST API – User Management

## Objective
To create a REST API using Flask that manages user data and supports basic CRUD operations.

## Tools Used
- Python
- Flask
- Postman

## Project Description
This project implements a RESTful API using Flask.  
The API allows users to be created, retrieved, updated, and deleted using HTTP methods.  
User data is stored in an in-memory dictionary.

## API Endpoints

| Method | Endpoint | Description |
|------|---------|------------|
| GET | /users | Get all users |
| GET | /users/<id> | Get user by ID |
| POST | /users | Create a new user |
| PUT | /users/<id> | Update an existing user |
| DELETE | /users/<id> | Delete a user |

## How to Run the Project

1. Install Flask:
pip install flask
