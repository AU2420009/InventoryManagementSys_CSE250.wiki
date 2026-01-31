# Database Inventory







## Entities



1. Product

2. Customer

3. Order

4. Order-Item



### Product



1. Product-ID (Primary Key)
2. Name
3. Price
4. Quantity-Available

Quantity-Available is inventory count, it will decrease when order is placed



### Customer



1. Customer-ID (Primary Key)
2. Name
3. Phone



### Order



1. Order-ID (Primary Key)
2. Customer-ID (Foreign Key)
3. Order-Date

4. Total-Amount



### Order-Item



1. Order-ID (Foreign Key)
2. Product-ID (Foreign Key)
3. Quantity-Ordered
4. Price-at-Order-Time
5. Primary Key(Order-ID, Product-ID) (a composite key in Order-Item which ensures unique combinations of values of Order-ID and Product-ID)







