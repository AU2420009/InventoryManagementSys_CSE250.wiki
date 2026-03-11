# System Architecture

The Inventory Management System follows a three-layer architecture:

1. Presentation Layer (Frontend)
2. Application Layer (Backend)
3. Data Layer (Database)

## Frontend
The frontend is built using Vite with HTML, CSS, and JavaScript.

Responsibilities:
- Display the user interface
- Send requests to the backend API
- Display data returned from the database

## Backend
The backend is implemented using Node.js with Express.js.

Responsibilities:
- Handle API requests
- Execute SQL queries
- Communicate with the database

## Database
MariaDB is used as the relational database.

Responsibilities:
- Store product and order data
- Maintain relationships between entities
- Ensure data integrity using keys and constraints

## Architecture Flow

User → Frontend → Backend API → Database

The frontend sends HTTP requests to the backend server, which processes the request and interacts with the MariaDB database.