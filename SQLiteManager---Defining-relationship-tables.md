## Defining relationships between tables
If you need to create relationship tables (in case that you need to map two tables together for example) there are also systems in place for that!
Let's take our "User" class from the previous example: A user might create posts, and we want to link these posts back to the user.
For this there is another attribute available: [SqliteForeignKey(string childTableName)]. The variable "childTableName" refers to the name our relationship table will have in our database.
You can either set this attribute only on the parent class (in our case "User", since it holds a list of children) or for two-way linking you can also set the attribute on the children class, as shown in this example.

Lets define our "Post" class and extend our "User" class!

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
	
	[SqliteForeignKey("mapping_user_posts")] // Tell SQLiteManager that our relationship table will be called "mapping_user_posts"
	public List<Post> Posts {get; set; } // Contains all posts made by this user
	
	public User(TableDefinition<User> table): base(table) { } // Default constructor; required by DatabaseEntry<T>
	
	// Constructors, methods, etc...
}

[SqliteTable]
class Post : DatabaseEntry<Post>
{
	[SqliteNotNull]
	public string Title {get; set; }
	
	[SqliteNotNull
	public string Content { get; set; }
	
	[SqliteNotNull]
	public DateTime CreationDate { get; set; }
	
	[SqliteForeignKey("mapping_user_posts")] // Tell SQLiteManager that our relationship table will be called "mapping_user_posts"
	public User Author { get; set; ] // Contains the parent for this post
	
	public User(TableDefinition<User> table): base(table) { } // Default constructor; required by DatabaseEntry<T>
	
	// Constructors, methods, etc...
}
```

And with this everytime a user creates a post and we save our user object to the database, SQLiteManager will automatically save their posts to the database and also update our relationship table!
***

> Next up: [Selecting data](https://github.com/BlackTasty/Tasty.Toolkit/wiki/SQLiteManager---Selecting-data)