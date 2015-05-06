## Page
```cs
int totalCount = 0;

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
        new { CustomerId = 10 })
    .Page(10, 100, out totalCount);
```