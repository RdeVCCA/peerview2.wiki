# Data types
I will use these data types below. Note that they don't suggest anything about their size (like `int` doesn't necessarily mean a 32-bit integer).
- `str`
- `float`
- `int`
- `bool`
- `enum()`
  - An enum is a set of possible values that the column can have.
- A `?` behind means that the field may be `NULL`. It will not be `NULL` otherwise.
  - Note that in TypeScript, a `?` used the same way actually means a variable could be `undefined`, not `null`.
- `date`
  - Specifically refers to an ISO 8601 date (see below). Should be stored internally as an ordinary string.
- `unix`
  - Refers to a UNIX timestamp (see below). Should be stored internally as an integer.

## UNIX timestamp
The UNIX timestamp counts the number of seconds since 1st January 1970, 00:00:00 UTC. It is represented as an `int`.

## ISO 8601
ISO 8601 is a standard defined to write timestamps. Its main advantage is that you can sort a list of such dates alphabetically and, because of the way it is written, it will come out sorted chronologically (excluding time zone). In short, the standard is
```
YYYY-mm-ddTHH:MM:SSZ
```
where
- YYYY is the year
- mm is the month
- dd is the day
- HH is the hour (24-hour clock)
- MM is the minute
- SS is the second
- Z is the timezone (Singapore's is `+08:00`)
- T is just the letter T.

# Databases
- Note that collations only apply to `str`s. If it's blank, that means it's either not a `str` or the collation is supposed to be `utf8mb4_unicode_520_ci`. For more information look at the "MySQL" wiki page.
- If there is no default value, then the "default" column will be empty. If it's null, it will be `NULL`. If it's an empty string, it will be `''`.
## `accounts`
| Name            | Type  | Collation                                       | Default    | Key properties |
|-----------------|-------|-------------------------------------------------|------------|----------------|
| `id`            | `int` |                                                 |            | PK, AI         |
| `email`         | `str` | `utf8mb4_bin`                                   |            | U              |
| `tag`           | `str` | `utf8mb4_bin` or `utf8mb4_unicode_520_ci` (TBC) | `''`       |                |
| `points`        | `int` |                                                 | `0`        |                |
| `pfp_link`      | `str` | `utf8mb4_bin`                                   | `''` (TBC) |                |
| `notes_visited` | `int` |                                                 | `0`        |                |

## `notes`
| Name            | Type                                                                                                                             | Collation | Default | Key properties |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------|-----------|---------|----------------|
| `id`            | `int`                                                                                                                            |           |         | PK, AI         |
| `title`         | `str`                                                                                                                            |           |         |                |
| `description`   | `str`                                                                                                                            |           |         |                |
| `type`          | `enum('GoogleDocument', 'GoogleDriveFolder', 'GoogleSlides', 'JupyterNoteook', 'Image', 'Video', 'Quizlet', 'Notion', 'Others')` |           |         |                |
| `link`          | `str`                                                                                                                            |           |         |                |
| `topics`        | `str`                                                                                                                            |           | `''`    |                |
| `year`          | `enum(1, 2, 3, 4, 5, 6, 7)`                                                                                                      |           |         |                |
| `term`          | `enum(1, 2, 3, 4)`                                                                                                               |           | `1`     |                |
| `is_file`       | `bool`                                                                                                                           |           |         |                |
| `status`        | `enum(1, 2, 3)`                                                                                                                  |           | `1`     |                |
| `creation_date` | `date`                                                                                                                           |           |         |                |
| `visits`        | `int`                                                                                                                            |           | `0`     |                |

## `comments`
| Name      | Type   | Collation | Default | Key properties          |
|-----------|--------|-----------|---------|-------------------------|
| `id`      | `int`  |           |         | PK, AI                  |
| `user_id` | `int`  |           |         | REFERENCES(accounts.id) |
| `note_id` | `int`  |           |         | REFERENCES(notes.id)    |
| `comment` | `str`  |           |         |                         |
| `time`    | `unix` |           |         |                         |

## WIP