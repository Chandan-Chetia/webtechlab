# Book World – Node.js + SQLite

A simple online book store. Click **Buy Now** on a book, fill the popup form, and the order is saved in a database.

## Screenshots

### Home page
![Book World home page](images/index.png)

### Order form (popup)
![Order form popup](images/form.png)

### Output — saved order / orders list
![Saved order output](images/output.png)

## Folder structure

```
bookstore/
├── server.js        ← Node server + SQLite database code
├── package.json     ← project info and dependencies
├── README.md        ← this file
└── public/
    ├── index.html   ← the website
    ├── style.css    ← the styles
    └── script.js    ← popup form logic
```

## 1. Requirements
```
cd 'c:/Users/chand/OneDrive/Desktop/B Tech/5th sem/WEB-Lab/26/bookstore'
```

- Node.js 18 or newer – check with `node -v` (download from https://nodejs.org)

## 2. Run the project

Open a terminal inside the `bookstore` folder:

```bash
npm install
npm start
```

You should see: `Server running at http://localhost:3000`

Open http://localhost:3000 in your browser. Press `Ctrl + C` to stop the server.

> Open the site through `http://localhost:3000`, not by double-clicking `index.html`, otherwise the form cannot reach the server.

## 3. Place an order

1. Click **Buy Now** on any book.
2. Fill in name, phone (10 digits), address and quantity.
3. Click **Submit Order**.

The order is saved in `bookstore.db` (created automatically on first run). The total price is calculated by the server.

## 4. See the database in the terminal

### Option A – sqlite3 command-line tool

Install it if needed:

| System | Command |
|---|---|
| Windows | `winget install SQLite.SQLite` |
| Mac | Already installed (or `brew install sqlite`) |
| Ubuntu/Linux | `sudo apt install sqlite3` |

Then open the database:

```bash
sqlite3 bookstore.db
```

Inside the `sqlite>` prompt:

```sql
.tables                                   -- list tables
.headers on                               -- show column names
.mode column                              -- nice table layout

SELECT * FROM orders;                     -- all orders
SELECT * FROM orders WHERE book = 'Python Programming';
SELECT SUM(total) FROM orders;            -- total sales amount
SELECT book, COUNT(*) FROM orders GROUP BY book;   -- orders per book

DELETE FROM orders WHERE id = 1;          -- delete one order

.quit                                     -- exit
```

Every SQL command ends with a semicolon `;`. Commands starting with a dot don't need one.

### Option B – one-line command

```bash
sqlite3 -header -column bookstore.db "SELECT * FROM orders;"
```

### Option C – no sqlite3 installed? Use the browser

With the server running, open http://localhost:3000/api/orders to see all orders as JSON.

## 5. Reset everything

Stop the server and delete `bookstore.db`. A new empty one is created on the next start.

## Adding or changing books

Book prices are listed in the `prices` object at the top of `server.js`. If you add a new book card in `index.html`, add the same book name and price there too.

## Troubleshooting

- **`npm` is not recognized** → install Node.js and reopen the terminal.
- **Port 3000 already in use** → close the other program or change `3000` at the bottom of `server.js`.
- **Form says "Something went wrong"** → make sure the server is running and you opened `http://localhost:3000`.
