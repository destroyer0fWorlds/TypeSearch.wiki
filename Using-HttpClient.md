Add a reference to the library
```c#
using TypeSearch;
using Newtonsoft.Json;
```
Create a search definition to find a user named "John Doe"
```c#
var searchDefinition = new SearchDefinition<UserModel>();
searchDefinition.Filter
   .Where(i => i.FirstName).IsEqualTo("John")
   .And(i => i.LastName).IsEqualTo("Doe");
```
POST the search request
```c#
var jsonString = JsonConvert.SerializeObject(searchDefinition);
var content = new StringContent(jsonString, Encoding.UTF8, "application/json");
var result = await client.PostAsync(myCoolApp.com/api/users/search, content);
var resultContent = await result.Content.ReadAsStringAsync();
if (result.IsSuccessStatusCode)
{
   return JsonConvert.DeserializeObject<SearchDefinition<UserModel>>(resultContent);
}
else
{
   throw new Exception($"User search failed ({result.ReasonPhrase}). Details: {resultContent}");
}
```
Receive the search request at the API controller
```c#
using TypeSearch;
...

[Route("api/[controller]")]
[ApiController]
public class UsersController
{
   private readonly MyCoolAppDbContext _dbContext;

   public UsersController(MyCoolAppDbContext myCoolAppDbContext) 
   {
      _dbContext = myCoolAppDbContext;
   }

   [HttpPost]
   [Route("search")]
   public ActionResult Search(SearchDefinition<UserModel> searchDefinition)
   {
      try {
         // Convert EF models to application models
         var userModels = _dbContext.Users.Select(i => new UserModel(i));

         // Search
         var searcher = new Searcher<UserModel>(userModels);
         var searchResults = searcher.Search(userModels);
         
         return Ok(searchResults);
      }
      catch (Exception ex) {
         return StatusCode(500, ex);
      }
   }
}
```