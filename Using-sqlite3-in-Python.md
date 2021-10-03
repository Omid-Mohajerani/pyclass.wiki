### Creating a Connection to a SQLite Database

```python
import sqlite3

connection = sqlite3.connect("addressbook.db")
```
### Adding Data to the SQLite Database
```python
import sqlite3
connection = sqlite3.connect("addressbook.db")
cursor = connection.cursor()
cursor.execute("CREATE TABLE contacts (name TEXT, phone TEXT)")
connection.commit()
connection.close()
```
### Adding Data to the SQLite Database
```python
import sqlite3
connection = sqlite3.connect("addressbook.db")
cursor = connection.cursor()
cursor.execute("INSERT INTO contacts VALUES ('Omid Mohajerani', '0175641212')")
cursor.execute("INSERT INTO contacts VALUES ('Mahboob Maleki', '0175641111')")
connection.commit()
connection.close()
```
### Reading Data from the SQLite Database
```python
import sqlite3
connection = sqlite3.connect("addressbook.db")
cursor = connection.cursor()
rows = cursor.execute("SELECT name, phone FROM contacts").fetchall()
print(rows)
connection.close()
```

```python
import sqlite3
connection = sqlite3.connect("addressbook.db")
cursor = connection.cursor()
name = 'Omid Mohajerani'

rows = cursor.execute(
    "SELECT name, phone FROM contacts WHERE name = ?",
    (name,),
).fetchall()
print(rows)
connection.close()
```
### Modifying Data in the SQLite Database
```python
import sqlite3
connection = sqlite3.connect("addressbook.db")
cursor = connection.cursor()
phone = "0175121212"
name = "Omid Mohajerani"
cursor.execute(
    "UPDATE contacts SET phone = ? WHERE name = ?",
    (phone, name)
)
connection.close()
```
```python
import sqlite3
connection = sqlite3.connect("addressbook.db")
cursor = connection.cursor()
name = "Omid Mohajerani"
cursor.execute(
    "DELETE FROM contacts WHERE name = ?",
    (name,)
)
connection.close()
```