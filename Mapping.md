## Manual Mapping by ForEach
```cs
List<Customer> customers =
    db.Query<Customer>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })
    .ForEach((model, currentRow, state) =>
     {
         model.CustomerId = currentRow.Get<int>("CustomerId");
         model.Name = currentRow.Get<string>("Name");
     })
    .Fetch();
```