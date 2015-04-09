## Target models
```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }

    public List<CustomerPurchase> Purchases { get; set; } 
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
            CustomerPurchases Purchase
        on
            CustomerPurchase.CustomerId = Customer.CustomerId
        where 
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId,
            Purchase.PurchaseNo",
        new { CustomerId = 10 })
    .Unique("CustomerId")
    .Each((model, row) =>
    {
        if (model.Purchases == null)
        {
            model.Purchases = new List<CustomerPurchase>();
        }

        if (row["PurchaseNo"] != DBNull.Value)
        {
            CustomerPurchase purchase = new CustomerPurchase();
            purchase.CustomerId = row.Get<int>("CustomerId");
            purchase.PurchaseNo = row.Get<int>("PurchaseNo");
            purchase.PurchaseContent = row.Get<string>("PurchaseContent");

            model.Purchases.Add(purchase);
        }        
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
        left join
            CustomerPurchases Purchase
        on
            CustomerPurchase.CustomerId = Customer.CustomerId
        where 
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId,
            Purchase.PurchaseNo",
        new { CustomerId = 10 })
    .Unique("CustomerId")
    .Each((model, row) => 
    {
        row.Map(model, x => x.Purchases, "PurchaseNo").Do();
    })
    .List();
```