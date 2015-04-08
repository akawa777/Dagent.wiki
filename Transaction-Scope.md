```cs
DagentDatabase db = new DagentDatabase("connectionStringName");

using (ITransactionScope scope = db.TransactionScope())
{
    Customer customer = new Customer { CustomerId = 1 };

    db.Command<Customer>("Customer", "CustomerId").Map((updateRow, model) =>
    {
        updateRow["Name"] = "Ziba-nyan";
    })
    .Insert(customer);

    scope.Commit();

    db.Command<Customer>("Customer", "CustomerId").Map((updateRow, model) =>
    {
        updateRow["Name"] = "Buchi-nyan";
    })
    .Update(customer);

    scope.Rollback();
}
```