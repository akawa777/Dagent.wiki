```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }
    public int CustomerCategory { get; set; }
}

public class CustomerCategory
{
    public int CustomerCategoryId;
    public int CategoryName;
}

List<Customer> customers =
    db.Query<Customer>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })    
    .ForEach((model, currentRow, state) => model.CustomerCategory = currentRow.Map<CustomerCategory>())
    .Fetch();
```