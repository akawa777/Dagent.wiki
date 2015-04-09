## Mapping by ForEach
```cs
List<Customer> customers =
    db.Query<Customer>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })
    .Each((model, row, state) =>
    {
        model.CustomerId = row.Get<int>("CustomerId");
        model.Name = row.Get<string>("Name");
    })
    .Fetch();
```