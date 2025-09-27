# DB Schema

This document describes the database table schemas used in the project.
 
## Tables

List of tables

### `contacts`

Stores contact information

| Column Name  | Data Type      | Constraints          | Description |
|-----------------------|---------------------|-------------------------|------------------|
| id          | SERIAL               | PRIMARY KEY         | Unique identifier for each contact. |
| first_name  | VARCHAR(128)         | NOT NULL            | The first name of the contact. |
| last_name   | VARCHAR(128)         | -                   | Last name of the contact. |
| number      | CHAR(15)             | NOT NULL            | Phone number of the contact. |
| email       | VARCHAR(254)         | -                   | Email of the contact. |


