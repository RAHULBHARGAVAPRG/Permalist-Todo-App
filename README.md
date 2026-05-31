# Permalist - To-Do List App

An Express.js to-do list application with PostgreSQL database. Users can add, edit, and delete items.

## How to Run

1. Ensure PostgreSQL is running on your machine.
2. Update database credentials in `index.js` (user, host, database, password, port).
3. Run the SQL queries in `queries.sql` to set up the database table.
4. Start the server:

```bash
npm install
node index.js
```

Then open http://localhost:3000 in your browser.

## Dependencies

- Express
- EJS (templating)
- body-parser
- pg (PostgreSQL client)
