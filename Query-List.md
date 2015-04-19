## Single by Table Name
```cs
List<Customer> customers = 
    db.Query<Customer>(new { BusinessId = 10 }).List();               
```
## List by Sql
```cs
List<Customer> customers = 
    db.Query<Customer>(
        "select * from Customers where CustomerId > @CustomerId", 
        new { CustomerId = 10 })
    .List();               
```