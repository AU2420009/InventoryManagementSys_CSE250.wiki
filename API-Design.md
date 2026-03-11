# API Design

The backend exposes REST-style API endpoints to interact with the database.

These endpoints allow the frontend to retrieve and modify inventory data.

## Example Endpoints

### Get All Products
`GET /products`

Returns a list of all products in the inventory.

### Add Product
`POST /products`

Adds a new product to the inventory.

### Create Order
`POST /orders`

Creates a new order placed by a customer.

### Get Order Details
`GET /orders/{order_id}`

Returns information about a specific order including the products included in that order.

These endpoints will communicate with the MariaDB database through SQL queries executed by the Node.js backend.