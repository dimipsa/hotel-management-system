# Hotel Management System

A Python-based hotel management system developed using
Object-Oriented Programming (OOP) principles.

## Project Overview

This project simulates common hotel operations, including
guest registration, room allocation, billing and staff management.

The objective is to demonstrate how Python classes, inheritance
and exception handling can be applied to real-world business scenarios.

## Features

- Guest check-in and check-out
- Room availability validation
- Automatic bill calculation
- Staff registration and salary management
- Duplicate booking prevention
- Input validation and exception handling

## Technologies

- Python 3
- Jupyter Notebook
- Visual Studio Code

## Object-Oriented Design

| Class | Responsibility |
|-------|----------------|
| Person | Stores common personal information |
| Guest | Manages room assignments and billing |
| Staff | Manages employee details and salary increases |
| Hotel | Coordinates guest and staff operations |

## Business Rules

- Each room can have only one active booking.
- The number of nights must be a positive integer.
- Nightly rates cannot be negative.
- Salaries and salary increases must be positive.
- The same staff object cannot be registered twice.

## Example Scenario

The notebook demonstrates a hotel management workflow
using a fictional hotel named Galaxy.

| Operation | Result |
|-----------|--------|
| Guest check-in | Two guests registered |
| Room allocation | Rooms 101 and 102 |
| Employee registration | Two employees registered |
| Salary increase | €1,500 to €1,700 |
| Guest check-out | Room 101 becomes available |
| Duplicate booking attempt | Rejected |

## How to Run

1. Clone or download this repository.
2. Open the notebook in VS Code or Jupyter Notebook.
3. Select a Python 3.9+ kernel.
4. Run all cells in sequential order.

The project uses built-in Python functionality.
A Jupyter-compatible environment is required to execute the notebook.

## Project Files

- [hotel_management.ipynb](hotel_management.ipynb) – Complete implementation, documentation and examples.
- `.gitignore` – Git exclusion rules.
- `README.md` – Project documentation.

## Future Improvements

- SQL database integration
- Unique guest and employee identifiers
- Room reservation and cancellation management
- Revenue reporting and financial analytics
- Automated unit testing
- Interactive user interface
