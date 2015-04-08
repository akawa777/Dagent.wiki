## Mapping by automatic
```cs
Customer customer = new Customer { CustomerId = 1, Name = "Ziba-nyan" };

db.Command<Customer>("Customers", "CustomerId").Insert(customer);

customer.Name = "Buchi-nyan";
db.Command<Customer>("Customers", "CustomerId").Update(customer);

db.Command<Customer>("Customers", "CustomerId").Delete(customer);
```
## Mapping by manual
```cs
Customer customer = new Customer { CustomerId = 1 };            

db.Command<Customer>("Customer", "CustomerId").Map((updateRow, model) =>
{
    updateRow["Name"] = "Ziba-nyan";
})
.Insert(customer);
```