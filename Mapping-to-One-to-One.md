## Target models
```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }
    public CustomerCategory CustomerCategory { get; set; }
}

public class CustomerCategory
{
    public int CustomerCategoryId { get; set; }
    public string CategoryName { get; set; }
}
```
## Mapping by manual
```cs
List<Customer> customers =
    db.Query<Customer>(@"
        select 
            * 
        from 
            Customers Customer
        inner join
            CustomerCategories Category
        on
            Category.CustomerCategoryId = Customer.CustomerCategoryId
        where 
            Customer.CustomerId > @CustomerId",
    new { CustomerId = 10 })
    .ForEach((model, currentRow, state) =>
    {
        CustomerCategory category = new CustomerCategory();
        category.CustomerCategoryId = currentRow.Get<int>("CustomCaregoryId");
        category.CategoryName = currentRow.Get<string>("CategoryName");

        model.CustomerCategory = category;
    })
    .Fetch();
```
## Mapping by Map function
```cs
List<Customer> customers =
    db.Query<Customer>(@"
        select 
            * 
        from 
            Customers Customer
        inner join
            CustomerCategories Category
        on
            Category.CustomerCategoryId = Customer.CustomerCategoryId
        where 
            Customer.CustomerId > @CustomerId",
        new { CustomerId = 10 })    
    .ForEach((model, currentRow, state) =>
    {
        model.CustomerCategory = currentRow.Map<CustomerCategory>();
    })
    .Fetch();
```