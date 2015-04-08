## Insert
```cs
Customer customer = new Customer { CustomerId = 1, Name = "Ziba-nyan" };

db.Command<Customer>("Customers", "CustomerId").Insert(customer);
```
## Update
```cs
customer.Name = "Buchi-nyan";
db.Command<Customer>("Customers", "CustomerId").Update(customer);
```
## Delete
```cs
db.Command<Customer>("Customers", "CustomerId").Delete(customer);
```
## Mapping by manual
```cs
Customer customer = new Customer();            

db.Command<Customer>("Customer", "CustomerId").Map((updateRow, model) =>
{
    updateRow["CustomerId"] = 1;
    updateRow["Name"] = "Ziba-nyan";
})
.Insert(customer);
```