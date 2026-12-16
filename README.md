<p><a href="https://github.com/harshitha-venkatesh-2204"><img src="https://raw.githubusercontent.com/harshitha-venkatesh-2204/harshitha-venkatesh-2204/main/assets/strip.svg" width="100%" alt="Harshitha Venkatesh"></a></p>

# Handbag store with React and Node.js

<p><img src="https://img.shields.io/badge/Web_app-cfc8e3?style=flat-square" alt="Web app"> <img src="https://img.shields.io/badge/JavaScript-f4e4a6?style=flat-square" alt="JavaScript"> <img src="https://img.shields.io/badge/React-bfe3cb?style=flat-square" alt="React"> <img src="https://img.shields.io/badge/Express-bfe3cb?style=flat-square" alt="Express"> <img src="https://img.shields.io/badge/MySQL-efc6d8?style=flat-square" alt="MySQL"></p>

An online handbag store with a React front end and an Express API on MySQL. Customers and employees sign in separately.

## Overview

- **Customers** register, sign in, reset a forgotten password, browse products, open a product page, fill a cart and check out.
- **Employees** sign in to their own dashboard.
- **The API** handles registration, both sign ins, password reset, the product list and the cart.

## Contents

| File | Description |
| --- | --- |
| `src/components/Main.js` | Routes |
| `src/components/Customers/` | Customer sign in, registration and dashboard |
| `src/components/Employee/` | Employee sign in and dashboard |
| `src/components/Products/` | Home page, product list, product page, cart and checkout |
| `src/server/index.js` | Express API on port 3001, using the MySQL database `dbms_project` |
| `public/` | AdminLTE template files and product images |

## How to run

```bash
npm install
npm start
node src/server/index.js
```

Run the last two commands in separate terminals. The site opens at `http://localhost:3000` and calls the API on port 3001.

## Notes

- The API needs a MySQL database called `dbms_project`. Its connection settings sit at the top of `src/server/index.js`.
- The table definitions are not in the repository, so the tables have to be created to match the queries in that file.

---

<sub>Part of <a href="https://github.com/harshitha-venkatesh-2204">Harshitha Venkatesh's work on GitHub</a>.</sub>
