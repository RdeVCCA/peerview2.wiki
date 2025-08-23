> [!IMPORTANT]
> tl;dr:
>
> - Use `utf8mb4` as the character encoding for tables. `utf8mb3` should not be used.
> - Use one of `utf8mb4_nopad_bin`, `utf8mb4_bin`, `utf8mb4_unicode_520_nopad_ci` or `utf8mb4_unicode_520_ci` as the collation for tables.
>   - Read below to see the difference.
> - Read the sections below to understand what character encoding and collation are.

MySQL is quite similar to SQLite but with an important difference: in SQLite you open a `.db` file directly. In MySQL, a server opens a database for you, where you can then use a connection to communicate with the server to retrieve data.

# Character encoding
Computers can only think in terms of binary and not text. Hence, engineers came up with a solution to allow computers to "understand" text: have every computer obey a huge table that maps bytes to characters. The problem is getting everyone to use the same table.

The most notable such table is ASCII which maps Latin letters, common symbols and special characters to numbers 0-127. However, the most common one today is called UTF-8, where every character can take anywhere from 1 to 4 bytes.

Quite a few of RdeV's sites actually have problems with character encoding. The problem is that the databases interpret raw bytes slightly differently from UTF-8 and most computers expect UTF-8, so when computers receive info from the database they end up interpreting the bytes wrongly and display garbage.

Now here's the fun part:

The default encoding is called `latin1`, which refers to ISO/IEC 8859-1:1998 (ISO 8859-1 in short) and many of the databases use `latin1` as their encoding, hence the error. But, according to the [official documentation](https://dev.mysql.com/doc/refman/8.4/en/charset-we-sets.html), `latin1` actually refers to `cp1252` (Windows 1252), a **different** character set designed to use up some remaining reserved characters in ISO 8859-1. In other words, every `latin1` string is a `cp1252` string, but not every `cp1252` string is a `latin1` string. Keep this in mind if you're making programs that try to decode the character encoding. In particular, Node.js' `Buffer` class supports `latin1` but not `cp1252` which causes some problems.

## MySQL and UTF-8
MySQL in the past messed up UTF-8 encoding slightly by using utf8mb3. utf8mb3 is basically UTF-8, but each character can only take up a maximum of 3 bytes. However, modern UTF-8 also contains characters that need 4 bytes to encode. To fix this, MySQL introduced utf8mb4, which is UTF-8 but every character can occupy up to 4 bytes.

# Collation
MySQL needs to know how to check if 2 strings are equal. The algorithm it uses is called "collation".

This might seem like a dumb thing to specify, but collation can change the behaviour of SQL queries dramatically. With the right collation, we can get MySQL to ignore case when doing `SELECT` statements. However, checking if 2 strings are equal while ignoring case isn't an easy problem considering all the languages Unicode supports.

## `ci`
Unicode sometimes puts out huge tables that specify letters that are just lowercase/uppercase versions of each other. MySQL uses these tables to ignore case. In the version of MySQL that cPanel uses, the latest version of this table is version 5.2.0 and can be found as `utf8mb4_unicode_520_ci`, where `520` is the version and `ci` means case-insensitive. There is a similar collation, `utf8mb4_unicode_ci` that is the same thing but an older version (4.0.0).

## `nopad`
`nopad` collations are collations that take into account trailing spaces. When using a `nopad` collation, `'a   ' != 'a'`. In contrast, for non-`nopad` collations, `'a   ' = 'a'`.

## Comparison table
|     |Exact match        |Ignore trailing space|Ignore case                                             |Ignore trailing space and case              |
|-----|-------------------|---------------------|--------------------------------------------------------|--------------------------------------------|
|4.0.0|`utf8mb4_nopad_bin`|`utf8mb4_bin`        |`utf8mb4_unicode_nopad_ci` or `utf8mb4_general_nopad_ci`|`utf8mb4_unicode_ci` or `utf8mb4_general_ci`|
|5.2.0|_(no such thing)_  |_(no such thing)_    |`utf8mb4_unicode_520_nopad_ci`                          |`utf8mb4_unicode_520_ci`                    |

The difference between `unicode` and `general` is that `unicode` collations follow Unicode exactly while `general` collations perform some shortcuts to make things a bit faster. However, servers nowadays are fast and the speed boost you get from `general` doesn't matter that much anymore. Use `unicode` instead.

# Fixing character encoding issues in the original database
> [!NOTE]
> The database migrator `db_migrate` will fix encoding errors for you.

There are many encoding errors in the original PeerView database. These are all caused by MySQL interpreting the raw bytes of a string as ISO 8859-1 when they were supposed to be interpreted as UTF-8.

To fix these, 2 commands need to be run:
```sql
ALTER TABLE tbl MODIFY COLUMN col VARCHAR(1000) CHARACTER SET latin1; -- only needed if importing from a file into a UTF-8 database
ALTER TABLE tbl MODIFY COLUMN col VARBINARY(1000);
ALTER TABLE tbl MODIFY COLUMN col VARCHAR(...) CHARACTER SET utf8mb4;
```
where
- `tbl` is the table with the column `col` that has the encoding error
- `...` is the original length of the data.

> [!IMPORTANT]
> These commands should be run after clicking on a _database_ on the left panel.
>
> Make sure you see something like this (I've selected a _database_, `peerview2` to run my SQL commands on):\
> ![image](https://github.com/user-attachments/assets/1fb67cf4-2e6f-4170-bafb-d1c46a393455)\
> And not this (I've selected a _table_, `accounts` to run my SQL commands on):\
> ![image](https://github.com/user-attachments/assets/8dc7a718-4a77-477d-b232-253a11757f75)


In phpMyAdmin, you can see the value of `...` in the autocomplete if you try to type in the column name in the "SQL" tab.\
![image](https://github.com/user-attachments/assets/0ab2d945-3446-49f8-a02e-d59887caf4dc)\
Here `...` is 64, because `title` was `VARCHAR(64)`.

Alternatively this can also be seen under the "Structure" tab when you view a table.\
![image](https://github.com/user-attachments/assets/5850a519-8522-4638-8dc0-f2d158bdfb7d)\
Take note of the value inside `VARCHAR`, this will be the value of `...` in the SQL statements to execute.