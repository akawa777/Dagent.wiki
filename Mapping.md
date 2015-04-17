## Basic
Properties will mapping the same column names.
## Config
### Target Model
```cs
public class User
{
    public int UserId { get; set; }
    public string Name { get; set; }
    public string FullName { get; set; }
}
```
### Property setting
```cs
List<User> customers =
    db.Query<User>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })
    .Config(config =>
    {
        config.Map<User>()
            .Column(x => x.UserId, "customerId")
            .Column(x => x.FullName, "name")
            .Ignore(x => x.Name);
    })    
    .List();
```
## Manual mapping by Each function
```cs
List<Customer> customers =
    db.Query<Customer>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })
    .Each((model, row) =>
    {
        model.CustomerId = row.Get<int>("CustomerId");
        model.Name = row.Get<string>("Name");
    })
    .List();
```