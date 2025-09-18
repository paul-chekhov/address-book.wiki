# DB Schema
 
## Tables

### contacts

Stores information about products, including their processed review summary, pros and cons.

| Column Name  | Data Type      | Constraints          | Description |
|-----------------------|---------------------|-------------------------|------------------|
| id          | SERIAL    | PRIMARY KEY   | Unique identifier for each contact. |
| first_name  | VARCHAR(128) | UNIQUE, NOT NULL    | The first name of the contact. |
| last_name   | TEXT         | -                   | Last name of the contact. |
| number      | TEXT[]       | NOT NULL            | Phone number of the contact. |
| email       | TEXT[]       | -                   | Email of the contact. |


