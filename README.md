# union-global-bank
 A banking website project with frontend (React), backend (Node.js/Express), and PostgreSQL database, including user authentication, dashboard, transaction management, and admin panel.
mkdir frontend backend database
# Union Global Bank

A banking website project with:
- Frontend: React.js
- Backend: Node.js/Express
- Database: PostgreSQL

## Features
- User authentication (registration, login, password reset)
- Dashboard with account overview and transaction history
- Fund transfer functionality
- Admin panel for user and transaction management

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/george1735/union-global-bank.git
   cd union-global-bank

  **What happens:**  
You’ll see a new file called `README.md` with all this information.

---

### 4. **Create a .gitignore File**
**Where:** In the main `union-global-bank` folder
**How:**  
Create a new file called `.gitignore`  
Add these lines:
**What happens:**  
This file tells Git to ignore `node_modules` and `.env` files (so they won’t be uploaded to GitHub).

---

### 5. **Push Your Changes to GitHub**
**Where:** In your terminal, inside the `union-global-bank` folder
**How:**
```bash
git add .
git commit -m "Initialized Union Global Bank project structure"
git push origin main
cd frontend
npx create-react-app
npm start
cd ../backend
npm init -y
npm install express cors body-parser dotenv pg sequelize bcrypt jsonwebtoken
// backend/app.js
const express = require('express');
const cors = require('cors');
const app = express();
require('dotenv').config();

app.use(cors());
app.use(express.json());

app.get('/', (req, res) => {
  res.send('Backend running!');
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`Server started on port ${PORT}`));
node app.js
psql -U postgres
CREATE DATABASE unionglobalbank;
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password VARCHAR(200) NOT NULL
);

CREATE TABLE transactions (
  id SERIAL PRIMARY KEY,
  user_id INTEGER REFERENCES users(id),
  amount NUMERIC(10,2),
  type VARCHAR(10), -- deposit, withdrawal, transfer
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
psql -U postgres -d unionglobalbank -f database/schema.sql
npm install --save-dev sequelize-cli
