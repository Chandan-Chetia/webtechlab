# Student Registration Form

A responsive student registration form built with HTML, CSS, JavaScript, Express, and SQLite.

## Screenshots

### Home page
![Book World home page](images/index.png)

### Output — saved order / orders list
![Saved order output](images/output.png)

## Run
```
cd 'c:/Users/chand/OneDrive/Desktop/B Tech/5th sem/WEB-Lab/24/std_registration'
```
From the project directory:

```powershell
npm install
npm start
```

Open `http://localhost:3000`. Registrations are saved in `std_registration.db` in the project directory. The server creates the database and `registrations` table on startup. Set `STD_REGISTRATION_DB_PATH` to use a different database file.

## Inspect registrations in PowerShell

From the project directory, run:
```
sqlite3 -header -column std_registration.db "SELECT * FROM registrations;"
```

```powershell
node -e "const fs=require('fs'); const init=require('sql.js'); (async()=>{const SQL=await init({locateFile:f=>require.resolve('sql.js/dist/'+f)}); const db=new SQL.Database(fs.readFileSync('std_registration.db')); const result=db.exec('SELECT * FROM registrations ORDER BY id DESC')[0]; const rows=result ? result.values.map(row=>Object.fromEntries(result.columns.map((column,index)=>[column, String(row[index] ?? '').replace(/\s+/g,' ').slice(0,10)]))) : []; console.table(rows); db.close(); })().catch(console.error);"
```

Use the form to submit registrations while the server is running. The server validates each submission before saving it.
