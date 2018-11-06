# Data Model

## Data Types
I have tried to use PostgreSQL data types where possible (https://www.postgresql.org/docs/11/datatype.html)

## Naming convention
- Use singulars for tables (i.e. Item not Items)
- Camel case for column names
- Always use ID rather than Id or id
- Don't prefix timestamps with utc, assume all timestamps are UTC.

## Item
An item is an individual task in Kanflow.


| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| id                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the todo item                                    |
| description          | varchar   |             | A longer description of the todo item                        |
| status               | enum      |             | ? The status that an item is in e.g. In Progress             |
| createdTimestamp     | timestamp |             | The datetime in UTC which the item was created               |
| lastUpdateTimestamp  | timestamp |             | The datetime in UTC which the item was last updated          |
| lastSyncTimestamp    | timestamp |             | The datetime in UTC which the item was last synchronised with todoist |
| todoistID            | varchar   |             | The ID for the task in todoist                               |

