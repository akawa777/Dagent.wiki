## Target models
```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }
    public int CustomerCategoryId { get; set; }

    public CustomerCategory Category { get; set; }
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
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId",
        new { CustomerId = 10 })
    .Each((model, row) =>
    {
        CustomerCategory category = new CustomerCategory();
        category.CustomerCategoryId = row.Get<int>("CustomCaregoryId");
        category.CategoryName = row.Get<string>("CategoryName");

        model.Category = category;        
    })
    .List();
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
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId",
        new { CustomerId = 10 })
    .Each((model, row) =>
    {
        row.Map(model, x => x.Category).Do();
    })
    .List();
```
