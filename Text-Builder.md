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
        {{where}} ";


TextBuilder textBuilder = new TextBuilder(
    selectSql, 
    new { where = "Customer.CustomerId > @CustomerId" }
);

string orderSql = @"
    order by
        {{order}} ";

textBuilder.Append(
    orderSql, 
    new { order = "Customer.CustomerId, CustomerPurchase.PurchaseNo" }
);

string sqlSelectOrder = textBuilder.Generate();

DagentDatabase db = new DagentDatabase("connectionStringName");

db.Query<Customer>(sqlSelectOrder, new { CustomerId = 10 })
.Unique("CustomerId")
.ForEach((sqlWithOrder, currentRow, state) =>
{
    currentRow.Map(model, x => x.CustomerPurchases).Do("PurchaseNo");
})
.Fetch();
```