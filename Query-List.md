## List by Sql
```cs
List<Customer> customers = 
    db.Query<Customer>(@"
        select
            *
         from
             Customers
         where
             CustomerId > @CustomerId
         order by
             CustomerId",
        new { CustomerCategoryId = 10 })
    .List();               
```