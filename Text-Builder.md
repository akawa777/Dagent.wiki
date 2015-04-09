## Creating a SQL
```cs
string selectSql = @"
    select 
        * 
    from 
        Customers Customer    
    where 
        {{condition}}";

TextBuilder textBuilder = new TextBuilder(
    selectSql,
    new { condition = "Customer.CustomerId > @CustomerId" }
);

string orderSql = @"
    order by
        {{sort}}";

textBuilder.Append(
    orderSql,
    new { sort = "Customer.Name" }
);

string sqlSelectOrder = textBuilder.Generate();

DagentDatabase db = new DagentDatabase("connectionStringName");

List<Customer> customers =
    db.Query<Customer>(sqlSelectOrder, new { CustomerId = 10 }).List();
```