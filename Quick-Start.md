Download the nuget package.
```
https://www.nuget.org/packages/TypeSearch/
```
Add a reference to the library.
```c#
using TypeSearch;
using TypeSearch.Criteria; // Optional
```
Create a data source.
```c#
public class User
{
   public int Id { get; set; }
   public string Username { get; set; }
   public DateTime DateOfBirth { get; set; }
}

public static class Users
{
   public static IEnumerable<User> GetUsers()
   {
      return new[]
      {
         new User()
         {
            Id = 1,
            Username = "qwerty",
            DateOfBirth = new DateTime(1990, 01, 01)
         },
         new User()
         {
            Id = 2,
            Username = "asdfg",
            DateOfBirth = new DateTime(2000, 02, 02)
         },
         new User()
         {
            Id = 3,
            Username = "zxcvb",
            DateOfBirth = new DateTime(2010, 03, 03)
         }
      };
   }
}
```
Create a search definition.
```c#
var searchDefinition = new SearchDefinition<User>();
searchDefinition.Filter.Where(i => i.Id).IsEqualTo(3);
```
Search and do something with the results.
```c#
var users = Users.GetUsers().AsQueryable();
var searchResults = new Searcher<User>(users).Search(searchDefinition);
// .Page                requested page number (zero based)
// .RecordsPerPage      requested number of records per page
// .TotalRecordCount    count of all records in the original data set (3 from Users.GetUsers())
// .FilteredRecordCount count of all records in the filtered data set (1 from Where(i => i.Id).IsEqualTo(3))
// .ResultSet           paged and filtered users
```