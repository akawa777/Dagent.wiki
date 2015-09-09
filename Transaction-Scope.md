## Transaction
```cs
DagentDatabase db = new DagentDatabase("connectionStringName");

using (ITransactionScope scope = db.TransactionScope())
{
    Customer customer = new Customer { CustomerId = 1, Name = "Ziba-nyan" };

    db.Command<Customer>("Customer", "CustomerId").Insert(customer);

    scope.Complete();
}
```