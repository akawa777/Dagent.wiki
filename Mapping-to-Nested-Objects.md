## Target Models
```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }

    public Address Address { get; set; } 
}

public class Address
{
    public string Street { get; set; }
    public string City { get; set; }
}
```
## Mapping by manual
```cs
List<Customer> customers =
    db.Query<Customer>(@"
        select 
            * 
        from 
            Customers        
        where 
            CustomerId > @CustomerId
        order by
            CustomerId",
        new { CustomerId = 10 })    
    .Each((model, row) =>
    {
        model.Adress = new Adress();
        model.Adress.Street = row.Get<string>("Street");
        model.Adress.City = row.Get<string>("City");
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
            Customers        
        where 
            CustomerId > @CustomerId
        order by
            CustomerId",
        new { CustomerId = 10 })    
    .Each((model, row) =>
    {
        row.Map(model, x => x.Adress).Do();
    })
    .List();
```
## Next Target Models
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
    public int ProductId { get; set; }
    public string PurchaseContent { get; set; }

    public Product Product { get; set; }
}

public class Product
{
    public int ProductId { get; set; }
    public string ProductName { get; set; }    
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
        inner join
            Products Product
        on
            Product.ProductId = Purcase.ProductId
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

            Product product = new Product();
            product.ProductId = row.Get<int>("ProductId");
            product.ProductName = row.Get<string>("ProductName");

            purchase.Product = product;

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
        inner join
            Products Product
        on
            Product.ProductId = Purcase.ProductId
        where 
            Customer.CustomerId > @CustomerId
        order by
            Customer.CustomerId,
            Purchase.PurchaseNo",
        new { CustomerId = 10 })
    .Unique("CustomerId")
    .Each((model, row) =>
    {
        row.Map(model, x => x.Purchases, "PurchaseNo")            
            .Each(purchase => 
            {
                row.Map(purchase, x => x.Product).Do();
            }).Do();       
    })
    .List();
```