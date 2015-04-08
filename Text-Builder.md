```cs
string selectSql = @"
    select 
        * 
    from 
        Customers Customer
    left join
        CustomerPurchases CustomerPurchase
    on                    
        CustomerPurchase.CustomerId = Customer.CustomerId
    where 
        {{condition}} ";


TextBuilder textBuilder = new TextBuilder(
    selectSql, 
    new { condition = "Customer.CustomerId > @CustomerId" }
);

string orderSql = @"
    order by
        {{sort}} ";

textBuilder.Append(
    orderSql, 
    new { sort = "Customer.CustomerId, CustomerPurchase.PurchaseNo" }
);

string sqlSelectOrder = textBuilder.Generate();

DagentDatabase db = new DagentDatabase("connectionStringName");

List<Customer> customers =
    db.Query<Customer>(sqlSelectOrder, new { CustomerId = 10 })
    .Unique("CustomerId")
    .ForEach((model, currentRow, state) =>
    {
        currentRow.Map(model, x => x.CustomerPurchases).Do("PurchaseNo");
    })
    .Fetch();
```