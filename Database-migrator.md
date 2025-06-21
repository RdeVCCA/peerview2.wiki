The database migrator's files are located in the `db_migrate` folder.

The database migrator is a script that only has to run **once**. Its only job is to generate CSV files that can be imported directly into the MySQL server via phpMyAdmin.

# Usage
- Export every table as CSV from phpMyAdmin
- Import every table into DB Browser for SQLite (this will lag, wait around 2 minutes)
- Export every table as JSON from DB Browser
  - The reason is because the JSON export from phpMyAdmin exports every value as a string, even numbers. DB Browser corrects this.
- Store all files in a folder called `data_json`.
- Run `npx tsx db_migrate/db_migrate.ts`.
- The script should produce a folder called `data_new`, containing CSVs of all the new data.
- Import the new CSVs into phpMyAdmin.

Take note that `db_migrate.ts` **does not** guarantee the correctness of the data. In other words, if the original database has mistakes (like duplicate usernames), then the output data will contain the same mistakes.

# Capabilities
`db_migrate.ts` will try to:
- Rename the tables
- Rename columns and drop unused ones
- Convert all data into coherent types (as documented in this wiki's "Database structure")
- Correct encoding errors

It will not:
- Guarantee that the output data can fulfill unique, primary key and foreign key constraints
- Guarantee that it can map the old way of storing subjects (via the `subjects` table) to the new way (storing string values directly) because not every combination of H-level and subject maps to a valid JC subject (for example, there is no H2 English).
  - Subjects that failed to be converted will be given the `'Invalid'` value. This value is not supposed to appear in the database, and any notes with an `'Invalid'` subject should be assigned a valid subject manually.