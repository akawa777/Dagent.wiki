Welcome to the Dagent wiki!

## Getting Started: Your first query
```cs
public class Customer
{
    public int CustomerId { get; set; }
    public string Name { get; set; }        
}

DagentDatabase db = new DagentDatabase("connectionStringName");
List<Customer> customers = db.Query<Customer>("select * from Customers").Fetch();
```

## Query
1. [Single](wiki/Query Single)
1. [List](wiki/Query List)
1. [Paging](wiki/Query Paging)
1. [Mapping](wiki/Mapping)
1. [Mapping to One-to-One](wiki/Mapping to One-to-One)
1. [Mapping to One-to-Many](wiki/Mapping to One-to-Many)

## Command
1. [Insert](wiki/Command Insert)
1. [Update](wiki/Command Update)
1. [Delete](wiki/Command Delete)

## Connection
1. [Connection Scope](wiki/Connection Scope)
1. [Transaction Scope](wiki/Transaction Scope)

## Extras
1. [Text Builder](wiki/Text Builder)