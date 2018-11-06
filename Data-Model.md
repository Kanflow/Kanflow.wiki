# Data Model

## Data Types
I have tried to use PostgreSQL data types where possible (https://www.postgresql.org/docs/11/datatype.html)

## Naming convention
- Use singulars for tables (i.e. Item not Items)
- Use past tense for actions e.g. completed not isComplete
- Camel case for column names
- Always use ID rather than Id or id
- Don't prefix timestamps with UTC, assume all timestamps are UTC.

## Item

### Description
An item is an individual task in Kanflow.

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| id                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the todo item                                    |
| description          | varchar   |             | A longer description of the todo item                        |
| status               | uuid      |             | The ID for the status that an item is in (e.g. In Progress)  |
| completed            | boolean   |             |                                                              |
| archived             | boolean   |             |                                                              |
| projectID            | uuid      |             | The uuid of the project that this item is for (internal ID)  |
| archivedTimestamp    | timestamp |             | The datetime in UTC which the item was archived              |
| completedTimestamp   | timestamp |             | The datetime in UTC which the item was completed             |
| createdTimestamp     | timestamp |             | The datetime in UTC which the item was created               |
| lastUpdateTimestamp  | timestamp |             | The datetime in UTC which the item was last updated          |
| lastSyncTimestamp    | timestamp |             | The datetime in UTC which the item was last synchronised with todoist |
| todoistID            | varchar   |             | The ID for the item in todoist                               |

### Notes
- Do we want to support multiple providers and change the todoistID to an externalID and a providerID?
- Should status be an enum or a string? String would provide more flexibility in supporting more states?
- Do we support deleted or remove completely?
- How do we track transition timestamps so we can work out how long an item stayed in each status?

## Status

### Description
Status is used to determine the stages an item can traverse in it's workflow.

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| id                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the status                                       |
| description          | varchar   | Not null    | A longer description of the status                           |
| archived             | boolean   |             |                                                              |
| archivedTimestamp    | timestamp |             | The datetime in UTC which the status was archived            |
| createdTimestamp     | timestamp |             | The datetime in UTC which the status was created             |
| lastUpdateTimestamp  | timestamp |             | The datetime in UTC which the status was last updated        |

### Notes



## Project

### Description
A project is used to group one or more items together. They are typically a finite piece of work which will eventually be completed

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| id                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the project                                      |
| description          | varchar   |             | A longer description of the project                          |
| completed            | boolean   |             |                                                              |
| archived             | boolean   |             |                                                              |
| archivedTimestamp    | timestamp |             | The datetime in UTC which the project was archived           |
| completedTimestamp   | timestamp |             | The datetime in UTC which the project was completed          |
| createdTimestamp     | timestamp |             | The datetime in UTC which the project was created            |
| lastUpdateTimestamp  | timestamp |             | The datetime in UTC which the project was last updated       |
| lastSyncTimestamp    | timestamp |             | The datetime in UTC which the project was last synchronised with todoist |
| todoistID            | varchar   |             | The ID for the task in todoist                               |

### Notes


## User

### Description
A user is a person who uses Kanflow

### Schema
| Column               | Data type | Constraints | Notes                                                        |
| :------------------- | :-------- | :-----------| :----------------------------------------------------------- |
| id                   | uuid      | PK.         |                                                              |
| name                 | varchar   | Not null    | The name of the user                                         |
| email                | varchar   | Not null    | The email address of the user                                |
| verified             | boolean   |             | If the email has been verified                               |
| password             | varchar   | Not null    | Bcrypt?                                                      |
| todoistAPIKey        | varchar   | Not null    |                                                              |

### Notes
- Is this the best place to store the API key?

## Kitten

![Kitten](https://proxy.duckduckgo.com/iu/?u=http%3A%2F%2Fimages2.fanpop.com%2Fimages%2Fphotos%2F5800000%2Fhappy-kitten-kittens-5890512-1600-1200.jpg&f=1)
