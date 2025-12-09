## SQL

```sql
CREATE DATABASE IF NOT EXISTS my_database;
USE my_database;

CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL
);
```

## Run the Application

```powershell
npm start
```

The server listens on `http://localhost:3000`.

## Test the Routes

Example endpoints (using Postman, Insomnia, or your browser):

- **POST** `http://localhost:3000/add` – body JSON: `{ "name": "John", "email": "john@example.com" }`
- **GET** `http://localhost:3000/records` – get all users.
- **GET** `http://localhost:3000/record/1` – get one user by id.
- **PUT** `http://localhost:3000/update/1` – body JSON: `{ "name": "New Name", "email": "new@example.com" }`
- **DELETE** `http://localhost:3000/delete/1` – delete user by id.
