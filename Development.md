_(don't confuse this with the "Deployment" page)_

In order to set up peerview2 development, you need:
- Node.js 18 (cPanel uses Node.js 18.20.7)
- MariaDB 10 (cPanel uses MariaDB 10.11.11)

# MariaDB
MariaDB is a MySQL server implementation. It's the recommended one and the one cPanel uses.

First, when installing MariaDB, you will be prompted to provide a username (usually `root`) and a password. Remember both of them.

After setup, use the provided MySQL client and make a new database:
```mysql
CREATE DATABASE database_name;
USE database_name;
```

Now you can populate the database with your usual SQL commands:
```mysql
CREATE TABLE messages (
  message TEXT
);
```

You can also use GUI programs like DBeaver, but I've never tried any of them. Alternatively you can use phpMyAdmin to manage your MySQL server, but that requires you to set up a PHP server (either manually or with XAMPP on Windows).

# Git clone
Just clone the repository.

# Writing the .env file
Now you need to create a file named `.env` in the project root. The .env file should be key-value pairs that hold environment variables (secrets) for the program.

```env
MYSQL_HOST="localhost"
MYSQL_USERNAME="your_username"
MYSQL_PASSWORD="your_password"
MYSQL_DATABASE="your_database_name"
```

- Replace `your_username` with the username you used in the MariaDB installation.
- Replace `your_password` with the password you used in the MariaDB installation.
- Replace `your_database_name` with the name you used when creating a new database.

In the cPanel server, a similar file exists. However the MySQL setup in cPanel will probably be different from your local one, so don't expect that file to work on your own computer.

# Node.js
Now run
```bash
npm install
```
to install all required dependencies.

## NPM tasks
> [!CAUTION]
> **NEVER** run any of these in cPanel! None of these will work in cPanel and will cause massive problems like spawning processes until it hits the limit, making the Node app impossible to stop and more.
>
> To deploy the code to the server, read the "Deployment" page.

I have defined 3 tasks in `package.json`:
- Running `npm run dev` will start a development server that will auto-refresh when you change a file.
  - Note that you don't have to compile the TypeScript files beforehand for this to work.
  - This command **will not** compile the TypeScript files for you.
- `npm run build` will compile all TypeScript files into a `dist/` folder.
  - This is **not** what Github Actions uses to compile the TypeScript files.
- `npm run start` will start the server.
  - This is **assuming you have compiled with `npm run build`**.
  - This is **not** what the server in cPanel runs to start the server (although for now they do call the same script, this may change in the future).

# Testing
Now you can go to <http://localhost:3000> to see your site.