## Data Types
I have tried to use PostgreSQL data types where possible (https://www.postgresql.org/docs/11/datatype.html)

## Naming convention
- Use singulars for tables (i.e. Item not Items)
- Use past tense for actions e.g. completed not isComplete
- Snake case for column names (apparently ORMs suck)
- Always use ID rather than Id or id
- Don't prefix timestamps with UTC, assume all timestamps are UTC.

## Item

### Description
An item is an individual task in Kanflow

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| ID                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the todo item                                    |
| description          | varchar   |             | A longer description of the todo item                        |
| status               | uuid      |             | The ID for the status that an item is in (e.g. In Progress)  |
| completed            | boolean   |             |                                                              |
| archived             | boolean   |             |                                                              |
| project_ID           | uuid      |             | The uuid of the project that this item is for (internal ID)  |
| archived_timestamp   | timestamp |             | The datetime in UTC which the item was archived              |
| completed_timestamp  | timestamp |             | The datetime in UTC which the item was completed             |
| created_timestamp    | timestamp |             | The datetime in UTC which the item was created               |
| last_updated_timestamp  | timestamp |             | The datetime in UTC which the item was last updated          |
| last_sync_timestamp    | timestamp |             | The datetime in UTC which the item was last synchronised with todoist |
| external_provider_ID      | uuid   |             | The ID for the external provider that the item is synchronised with                          |
| external_item_ID            | varchar   |             | The ID for the item at the external provider                            |

### Notes
- Do we support deleted or remove completely?
- How do we track transition timestamps so we can work out how long an item stayed in each status?
- Sub-tasks?

## Provider

### Description
A provider is a third party platform/product used to synchronise items with.

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :---------------------------------------------------------- |
| ID                   | uuid      | PK.         |                                                             |
| name                 | varchar   | Not null    | The name of the provider                                    |
| created_timestamp    | timestamp |             | The datetime in UTC which the status was created            |
| API_secret           | varchar   |             |                                                             |
| API_key              | varchar   |             |                                                             |

### Notes
- 

## Status

### Description
Status is used to determine the stages an item can traverse in it's workflow.

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| ID                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the status                                       |
| description          | varchar   | Not null    | A longer description of the status                           |
| archived             | boolean   |             |                                                              |
| archived_timestamp    | timestamp |             | The datetime in UTC which the status was archived            |
| created_timestamp     | timestamp |             | The datetime in UTC which the status was created             |
| last_updated_timestamp  | timestamp |             | The datetime in UTC which the status was last updated        |

### Notes
- 


## Project

### Description
A project is used to group one or more items together. They are typically a finite piece of work which will eventually be completed

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| ID                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the project                                      |
| description          | varchar   |             | A longer description of the project                          |
| completed            | boolean   |             |                                                              |
| archived             | boolean   |             |                                                              |
| archived_timestamp    | timestamp |             | The datetime in UTC which the project was archived           |
| completed_timestamp   | timestamp |             | The datetime in UTC which the project was completed          |
| created_timestamp     | timestamp |             | The datetime in UTC which the project was created            |
| last_updated_timestamp  | timestamp |             | The datetime in UTC which the project was last updated       |
| last_sync_timestamp    | timestamp |             | The datetime in UTC which the project was last synchronised with the provider |
| external_provider_ID      | uuid   |             | The ID for the external provider that the project is synchronised with                          |
| external_item_ID            | varchar   |             | The ID for the project at the external provider                            |

### Notes
- Notes for a project?

## User

### Description
A user is a person who uses Kanflow

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| ID                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the user                                         |
| email                | varchar   | Not null    | The email address of the user                                |
| verified             | boolean   |             | If the email has been verified                               |
| password             | varchar   | Not null    | Bcrypt?                                                      |


### Notes
- 

## Kitten

![Kitten](https://media.giphy.com/media/cPxRDvlSj9QKA/giphy.gif)
