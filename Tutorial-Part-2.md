# Replace the Country member with a reference to a Country entity
## Objective
In the following tutorial we take the result of [Part 1](https://github.com/Ausm/ObjectStore/wiki/Tutorial-Part-1) and improve it.
We will add a Country reference to our Customer entity in order to prevent redundant country names.

## Steps
### Country entity
Add a new Country entity class that look like this:
``` C#
[Table("Country", LoadBehavior.OnFirstAccessFullLoad)]
public abstract class Country
{
    [Mapping(FieldName="EntityId"), IsPrimaryKey]
    public abstract int Id { get; }

    [Mapping(FieldName = "Name")]
    public abstract string Name { get; set; }
}
```
The `LoadBehavior.OnFirstAccessFullLoad` parameter in the Table attribute tells the OR mapper to load all countries the first time anything is requested from this entity and reuse the result. A second load of that data from the database will only occur when `.ForceLoad()` is used.

### Register entity
Change the setup method to register the Country entity too, as shown here:
``` C#
RelationalObjectStore relationalObjectStore = 
	new RelationalObjectStore("Data Source=Database.db", DataBaseProvider.Instance)
		.Register<Customer>()
		.Register<Country>();
```

### Add foreign object mapping
Add the reference from the Customer entity to the Country by replacing this member:
``` C#
[Mapping(FieldName = "Country")]
public abstract string Country { get; set; }
```
with this one:
``` C#
[ForeignObjectMapping("Country")]
public abstract Country Country { get; set; }
```

### Create Country instance
Create the Country instance at the top of the main method straight after the setup so that it looks like this:
``` C#
Country country = ObjectStoreManager.DefaultObjectStore.CreateObject<Country>();
country.Name = "United States";
ObjectStoreManager.DefaultObjectStore.GetQueryable<Country>().Save();
```

### Use the created Country
Use the just created Country instance by assigning it to the Country member of the Customer by replacing this:
``` C#
customer.Country = "United States";
```
with this:
``` C#
customer.Country = country;
```

## Full example
Checkout the full example [here](https://dotnetfiddle.net/nijWBi). 










