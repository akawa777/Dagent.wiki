```cs
DagentDatabase db = new DagentDatabase("connectionStringName");

using(IConnectionScope scope = db.ConnectionScope())
{
    List<Customer> customers = db.Query<Customer>("Customers").Fetch();

    List<CustomerCategory> customerCategories 
        = db.Query<CustomerCategory>("CustomerCategory").Fetch();
}
```