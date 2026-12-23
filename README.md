# 🏡 Odoo Real Estate Management

## 📌 Project Overview
This project is developed using the Odoo framework. It focuses on learning Odoo module development and implementing a Real Estate Management system.

## 📚 Odoo Fundamentals Learned

### 1. Models
A Model in Odoo defines the structure of data and represents database records.

For example, in a Real Estate module, we create an `estate.property` model to manage property information.

### 2. Manifest File (`__manifest__.py`)
The manifest file contains module information and configuration.

It defines:
- Module name
- Version
- Dependencies
- Data files
- Installable status
- Application status

### 3. ORM (Object Relational Mapping)
ORM stands for Object Relational Mapping.

It connects Python objects with database tables and allows developers to perform database operations without writing SQL queries directly.

**Common ORM Methods:**
- `create()` – Create a new record.
- `search()` – Search records.
- `browse()` – Access records by ID.
- `write()` – Update records.
- `unlink()` – Delete records.

### 4. Security and Access Rights
Odoo provides security mechanisms to control user permissions.

The `security/ir.model.access.csv` file defines model-level access rights.

It controls four permissions:

| Permission | Description |
|---|---|
| Read | View records |
| Write | Edit records |
| Create | Create new records |
| Unlink | Delete records |

**Permission Values:**
- `1` – Allowed
- `0` – Not Allowed

Example: An internal user can read, create and edit properties but cannot delete them.

## 🛠️ Technologies Used
- Python
- Odoo Framework
- PostgreSQL
- XML
- CSV
- Git & GitHub

## 🎯 Learning Objectives
- Understand Odoo module structure.
- Learn how to create models and fields.
- Understand the manifest file.
- Learn ORM methods and database operations.
- Implement security and access rights.
- Practice Odoo development through a Real Estate project.

## 👩‍💻 Project Status
Currently under development.
