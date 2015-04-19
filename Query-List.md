## List by Table Name
```cs
List<Customer> customers = 
    db.Query<Customer>("Customers", new { CustomerCategoryId = 10 })
    .List();               
```
## List by Sql
```cs
List<Customer> customers = 
    db.Query<Customer>(@"
        select
            *
        from
            Customers
        where
            CustomerCategoryId = @CustomerCategoryId", 
        new { CustomerCategoryId = 10 })
    .List();               
```