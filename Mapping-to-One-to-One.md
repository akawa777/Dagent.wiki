## Target Models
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
```
## Mapping by Map function
```cs
List<Customer> customers =
    db.Query<Customer>(
        "select * from Customers where CustomerId > @CustomerId",
        new { CustomerId = 10 })    
    .ForEach((model, currentRow, state) =>
    {
        model.CustomerCategory = currentRow.Map<CustomerCategory>();
    })
    .Fetch();
```
## Mapping by manual
```cs
List<Customer> customers =
    db.Query<Customer>(
    "select * from Customers where CustomerId > @CustomerId",
    new { CustomerId = 10 })
    .ForEach((model, currentRow, state) =>
    {
        model.CustomerCategory = new CustomerCategory();
        model.CustomerCategory.CustomerCategoryId = currentRow.Get<int>("CustomCaregoryId");
        model.CustomerCategory.CategoryName = currentRow.Get<int>("CategoryName");        
    })
    .Fetch();
```