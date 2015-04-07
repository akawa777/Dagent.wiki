## Table Name
```cs
Customer customer = 
    db.Query<Customer>("Customers", new { CustomerId = 1 }).Single();
```
## Sql
```cs
Customer customer = 
    db.Query<Customer>(
        "select * from Customers where CustomerId = @CustomerId",
        new { CustomerId = 1 }
    ).Single();
```