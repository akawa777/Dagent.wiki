## Target models
```cs
public class Customer
{
    public Customer()
    {
        this.CustomerPurchases = new List<CustomerPurchase>();
    }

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