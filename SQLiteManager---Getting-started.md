
First of all you'll need the dependency. You can either
* Pull it from NuGet (recommended):
`Install-Package TastyApps.Core.SQLiteManager -Version 2.0.0.1`
* Pull from GitHub packages:
`dotnet add PROJECT package TastyApps.Core.SQLiteManager --version 2.0.0.1`
* Download and build this repository yourself download and build this repository yourself or pull it from NuGet (recommended):

## How to set up your database

Before you can work with your database you need to set it up, but this is done very easily.
Using class and property attributes you are able to turn any object into a table!

In this example we have a class "User" we want to turn into a table, so we can save user data in our database.
```csharp
class User
{
	public string Guid {get; set; }

	public string Name { get; set; }
	
	public DateTime Birthday { get; set; }
	
	public string Password { get; set; }
	
	public bool DarkMode {get; set; }
	
	public Image ProfilePicture {get; set; }
	
	// Constructors, methods, etc...
}
```

Here we have a class with 4 public properties, but we may also have methods, private fields and so on in our class. Also we do not want that data from our "ProfilePicture" property get saved into our table.
This is where we will use attributes and the new DatabaseEntry<T> class.
There are multiple attributes available for properties, each of which configures the corresponding column:
* [SqlitePrimaryKey]: If you use the DatabaseEntry class (recommended) you will barely use this attribute. Defines the column as PRIMARY KEY
* [SqliteNotNull]: Defines the column for this property as NOT NULL
* [SqliteUnique]: Defines the column as UNIQUE
* [SqliteDefaultValue(dynamic **value**)]: Configure a default value for this column. **value** is the default value for the column.
* [SqliteIgnore]: Tells SQLiteManager to ignore this property, thus excluding it from column generation.

Also a very important attribute: **[SqliteTable]**. Attaching this to a class allows SQLiteManager to discover the class and automate generation. This attribute also has an optional parameter "tableName", which allows you to overwrite the default name picked by SQLiteManager. (Name of class in uppercase + plural)

So in our example we would need to change our "User" class accordingly:

```csharp
[SqliteTable]
class User : DatabaseEntry<User>
{
	[SqliteUnique]
	public string Guid {get; set; }
	
	public string Name { get; set; }
	
	public DateTime Birthday { get; set; }
	
	[SqliteNotNull]
	public string Password { get; set; }
	
	[SqliteDefaultValue(true)]
	public bool DarkMode {get; set; }
	
	[SqliteIgnore]
	public Image ProfilePicture {get; set; }
	
	public User(TableDefinition<User> table): base(table) { } // Default constructor; required by DatabaseEntry<T>
	
	// Constructors, methods, etc...
}
```

No matter how many objects you want to turn into a table, using this system allows for maximum flexibility!

*Tip:* SQLiteManager will automatically update your tables when you add or remove columns!

***

> Next up: [Defining relationships between tables](https://github.com/BlackTasty/Tasty.Toolkit/wiki/SQLiteManager---Defining-relationship-tables)