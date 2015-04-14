## Basic
Properties will mapping the same column names.
## Config
Property can set for each column name.
### Target Model
```cs
public class User
{
    public int UserId { get; set; }
    public string UserName { get; set; }
}
```
### Property Setting
```cs
List<User> customers =
    db.Query<User>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })
    .Config(config =>
    {
        config.Map<User>()
            .Column("customerId", x => x.UserId)
            .Column("name", x => x.UserName);
    })    
    .List();
```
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