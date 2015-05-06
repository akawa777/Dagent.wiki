## Basic
Properties will mapping the same column names.
## Manual Mapping
### Target Model
```cs
public class User
{
    public int UserId { get; set; }
    public string Name { get; set; }
    public string FullName { get; set; }
}
```
## Mapping by Each function
```cs
List<User> users =
    db.Query<User>(@"
        select
           *
        from
            Customers
        where
            CustomerId > @CustomerId
        order by
            CustomerId",
        new { CustomerId = 10 })
    .Ignore(x => x.Name)
    .Each((model, row) =>
    {
        model.UserId = row.Get<int>("CustomerId");
        model.FullName = row.Get<string>("Name");
    })
    .List();
```