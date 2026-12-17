# Bookstore OOP Lab

A simple Python project demonstrating object-oriented programming through two classes: `Book` and `Coffee`.

## Project Overview

This project models a bookstore where users can create book and coffee objects, access their attributes, and call methods to perform different actions.

## Classes and Features

### Book

The `Book` class represents a book.

- `title`: Stores the book title.
- `page_count`: Stores the number of pages and validates that the value is an integer.
- `turn_page()`: Prints a message when turning a page.

### Coffee

The `Coffee` class represents a coffee item.

- `size`: Accepts Small, Medium, or Large.
- `price`: Stores the coffee price.
- `tip()`: Prints a message and increases the price by 1.

## Project Structure

```text
python-oop1-lab/
├── lib/
│   ├── book.py
│   ├── coffee.py
│   └── testing/
│       ├── book_test.py
│       └── coffee_test.py
├── Pipfile
├── Pipfile.lock
└── README.md
```

## Technologies Used

- Python
- pytest
- Pipenv
- Git and GitHub

## Setup

Clone the repository:

```bash
git clone https://github.com/stacyngari/python-oop1-lab.git
cd python-oop1-lab
```

Install dependencies and activate the virtual environment:

```bash
pipenv install
pipenv shell
```

## Running Tests

Run all tests:

```bash
pytest -v
```

Run the Book tests:

```bash
pytest -v lib/testing/book_test.py
```

Run the Coffee tests:

```bash
pytest -v lib/testing/coffee_test.py
```

## Test Results

All 7 tests passed successfully: 3 Book tests and 4 Coffee tests.

Add a screenshot of the successful test results below:

![Successful test results](screenshots/tests-passed.png)

## Author

Stacy Ngari

