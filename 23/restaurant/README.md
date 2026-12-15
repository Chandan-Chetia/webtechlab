# Delicious Restaurant – Simple Order App

A beginner-level Node.js + SQLite project. Click **Order Now**, fill the popup form, and the order is saved in a database.

## Screenshots

### Home page
![Book World home page](images/index.png)

### Order form (popup)
![Order form popup](images/form.png)

### Output — saved order / orders list
![Saved order output](images/output.png)

## Folder structure

```
restaurant/
├── server.js        ← Node server + SQLite database code
├── package.json     ← project info and dependencies
├── README.md        ← this file
└── public/
    ├── index.html   ← the website
    ├── style.css    ← the styles
    └── script.js    ← popup form logic
```

## 1. Requirements

- Node.js (version 18 or newer) – check with `node -v`
- Download from https://nodejs.org if you don't have it

## 2. Run the project

```
cd 'c:/Users/chand/OneDrive/Desktop/B Tech/5th sem/WEB-Lab/23/restaurant'
```

Open a terminal inside the `restaurant` folder and run:

```bash
npm install
npm start
```

You should see: `Server running at http://localhost:3000`

Open http://localhost:3000 in your browser. Press `Ctrl + C` in the terminal to stop the server.

## 3. Place an order

1. Click **Order Now** (or the **Order** button on any food card).
2. Fill in name, phone (10 digits), address, food item and quantity.
3. Click **Submit Order**.

The order is saved in a file called `orders.db`, which is created automatically the first time you start the server.

## 4. See the database in the terminal

### Option A – using the sqlite3 command-line tool (recommended)

Install it if needed:

| System | Command |
|---|---|
| Windows | `winget install SQLite.SQLite` (or download from https://sqlite.org/download.html) |
| Mac | Already installed. If not: `brew install sqlite` |
| Ubuntu/Linux | `sudo apt install sqlite3` |

Then, in the `restaurant` folder, open the database:

```bash
sqlite3 orders.db
```

Type these commands inside the `sqlite>` prompt:

```sql
.tables                          -- list all tables
.schema orders                   -- show how the table is built

.headers on                      -- show column names
.mode column                     -- nice table layout

SELECT * FROM orders;            -- show all orders
SELECT * FROM orders WHERE item = 'Pizza';   -- only pizza orders
SELECT COUNT(*) FROM orders;     -- how many orders

DELETE FROM orders WHERE id = 1; -- delete one order

.quit                            -- exit
```

Tip: every SQL command must end with a semicolon `;`. Commands that start with a dot (`.tables`, `.quit`) don't need one.

### Option B – one-line command (no interactive prompt)

```bash
sqlite3 -header -column orders.db "SELECT * FROM orders;"
```

### Option C – no sqlite3 installed? Use the browser

With the server running, open:

http://localhost:3000/api/orders

This shows every saved order as JSON.

## 5. Reset everything

To delete all orders, stop the server and delete the `orders.db` file. A fresh empty one is created next time you run `npm start`.

## Troubleshooting

- **`npm` is not recognized** → install Node.js and reopen the terminal.
- **Port 3000 already in use** → close the other program, or change `3000` at the bottom of `server.js`.
- **Page opens but the form says "Something went wrong"** → make sure the server is running and you opened the site through `http://localhost:3000`, not by double-clicking `index.html`.