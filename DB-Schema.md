# DB Schema

This document describes the database table schemas used in the project.
 
## Tables

List of tables

### `contacts`

Stores contact information

| Column Name  | Data Type      | Constraints          | Description |
|-----------------------|---------------------|-------------------------|------------------|
| id          | BIGINT AUTO INCREMENT| PRIMARY KEY         | Unique identifier for each contact. |
| first_name  | VARCHAR(128)         | NOT NULL            | The first name of the contact. |
| last_name   | VARCHAR(128)         | -                   | Last name of the contact. |
| email       | VARCHAR(256)         | -                   | Email of the contact. |
| birthday    | DATE                 | -                   | Contact birthday (yyyy-MM-dd). |
| address     | TEXT                 | -                   | Postal address. |
| telegram    | VARCHAR(64)          | -                   | Telegram contact. |
| twitter     | VARCHAR(64)          | -                   | Twitter contact. |
| notes       | TEXT                 | -                   | Notes about the contact. |

### `contact_phones`

Stores phones information

| Column Name  | Data Type      | Constraints          | Description |
|-----------------------|---------------------|-------------------------|------------------|
| id          | BIGINT AUTO INCREMENT| PRIMARY KEY                                                      | Unique identifier for each phone. |
| contact_id  | BIGINT               | NOT NULL, FOREIGN KEY REFERENCES contacts(id) ON DELETE CASCADE  | Foreign key to contacts(id) |
| phone_number| VARCHAR(32)          | NOT NULL                                                         | Phone number (normalized in application). |
| phone_type  | SMALLINT             | NOT NULL                                                         | Phone type (0=mobile,1=home,2=work) |

