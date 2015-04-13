## Each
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
## Config
### Target Model
```cs
public class User
{
    public int UserId { get; set; }
    public string UserName { get; set; }
}
```
### Set Column
```cs
List<User> customers =
    db.Query<User>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })
    .Config(config =>
    {
        config.Map<User>()
            .SetColumn("customerId", x => x.UserId)
            .SetColumn("name", x => x.UserName);
    })    
    .List();
```
