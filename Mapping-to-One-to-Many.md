## Target models
```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }
    public List<CustomerPurchase> CustomerPurchases { get; set; } 
}

public class CustomerPurchase
{
    public int CustomerId { get; set; }
    public int PurchaseNo { get; set; }
    public string PurchaseContent { get; set; }        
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
        left join
            CustomerPurchases CustomerPurchase
        on
            CustomerPurchase.CustomerId = Customer.CustomerId
        where 
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId,
            CustomerPurchase.PurchaseNo ",
        new { CustomerId = 10 })
    .Unique("CustomerId")
    .ForEach((model, currentRow, state) =>
    {
        if (model.CustomerPurchases == null)
        {
            model.CustomerPurchases = new List<CustomerPurchase>();
        }

        if (currentRow["PurchaseNo"] != DBNull.Value)
        {
            CustomerPurchase purchase = new CustomerPurchase();
            purchase.CustomerId = currentRow.Get<int>("CustomerId");
            purchase.PurchaseNo = currentRow.Get<int>("PurchaseNo");
            purchase.PurchaseContent = currentRow.Get<string>("PurchaseContent");

            model.CustomerPurchases.Add(purchase);
        }        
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
        left join
            CustomerPurchases CustomerPurchase
        on
            CustomerPurchase.CustomerId = Customer.CustomerId
        where 
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId,
            CustomerPurchase.PurchaseNo ",
        new { CustomerId = 10 })
    .Unique("CustomerId")
    .ForEach((model, currentRow, state) => 
    {
        currentRow.Map(model, x => x.CustomerPurchases).Do("PurchaseNo");
    })
    .Fetch();
```