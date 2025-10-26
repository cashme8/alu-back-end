# API

This project focuses on working with **REST APIs** using **Python** and the `requests` module.  
You’ll learn how to access and manipulate data from an external API, handle JSON responses, and export data in various formats.

---

## Project Overview

The goal of this project is to interact with the **JSONPlaceholder** API — a free fake REST API for testing and prototyping — to retrieve information about employee TODO lists.

You’ll build Python scripts that:
1. Retrieve an employee’s TODO list progress.
2. Export the data in **CSV** format.
3. Export the data in **JSON** format.
4. Export **all employees’** data in a single JSON file.

---

## Learning Objectives

By completing this project, you should be able to:

- Explain what an API is and how it works.
- Use the Python `requests` library to send HTTP requests.
- Parse JSON data in Python.
- Export structured data to CSV and JSON files.
- Follow **PEP8** standards and write clean, modular code.

---

## Technologies Used

- **Language:** Python 3.8+
- **Library:** `requests`
- **Style:** PEP8
- **Data Source:** [JSONPlaceholder](https://jsonplaceholder.typicode.com/)

---

## Files Description

| File Name | Description |
|------------|-------------|
| `0-gather_data_from_an_API.py` | Fetches and displays an employee’s TODO list progress. |
| `1-export_to_CSV.py` | Exports an employee’s TODO list data to a CSV file. |
| `2-export_to_JSON.py` | Exports an employee’s TODO list data to a JSON file. |
| `3-dictionary_of_list_of_dictionaries.py` | Exports all employees’ TODO lists into one JSON file. |

---

## Usage

Each script can be executed from the command line using the employee ID as an argument (except Task 3).

### Example:

```bash
$ python3 0-gather_data_from_an_API.py 2
Employee Ervin Howell is done with tasks(8/20):
     distinctio vitae autem nihil ut molestias quo
     suscipit repellat esse quibusdam voluptatem incidunt
     quo adipisci enim quam ut ab
     etc...

