## Using MariaDB, Adding Database for Inventory Management System
### Creating database Inventory
The following SQL command creates the database
<pre>Create database Inventory;</pre>
The following SQL command is used to see the database
<pre>show databases;</pre>
The following SQL command is used to use a particular database
<pre>use Inventory;</pre>
The following SQL command is used to create the table product
<pre>CREATE TABLE Product (
    Product_ID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) NOT NULL,
    Quantity_Available INT NOT NULL CHECK (Quantity_Available >= 0)
);</pre>
The following SQL command is used to create the table customer
<pre>CREATE TABLE Customer (
    Customer_ID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Phone VARCHAR(15)
);</pre>
The following SQL command is used to create the table Orders
<pre>CREATE TABLE Orders (
    Order_ID INT AUTO_INCREMENT PRIMARY KEY,
    Customer_ID INT NOT NULL,
    Order_Date DATE NOT NULL,
    Total_Amount DECIMAL(10,2),

    FOREIGN KEY (Customer_ID) REFERENCES Customer(Customer_ID)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
</pre>
The following SQL command is used to create the table Order_Item
<pre>CREATE TABLE Order_Item (
    Order_ID INT NOT NULL,
    Product_ID INT NOT NULL,
    Quantity_Ordered INT NOT NULL,
    Price_At_Order_Time DECIMAL(10,2) NOT NULL,

    PRIMARY KEY (Order_ID, Product_ID),

    FOREIGN KEY (Order_ID) REFERENCES Orders(Order_ID)
        ON DELETE CASCADE
        ON UPDATE CASCADE,

    FOREIGN KEY (Product_ID) REFERENCES Product(Product_ID)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
</pre>
The following SQL command is used to see the created tables
<pre>show tables;</pre>
The following SQL command is used to see the table structure for each table
<pre>desc Product;
desc Customer;
desc Orders;
desc Order_Item;
</pre>

