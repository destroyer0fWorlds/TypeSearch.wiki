User query given a multi-tenant cloud app:
```c#
using TypeSearch;

namespace MyCoolApp {
     public class UserReports {
          public IEnumerable<User> Foo() {
               // For a given tenant, get users with a local account who have logged in within the last week
               // Sort by LastName, FirstName
               // Page the data (50 records per page, get page 1 first)
               var tenantId = 35;
               var pastWeek = DateTime.Now.AddDays(-7);

               // Build the search parameters
               var searchDefinition = new SearchDefinition<User>(page: 1, recordsPerPage: 50);
               searchDefinition.PreFilter
                    .Where(i => i.TenantId).IsEqualTo(tenantId);
               searchDefinition.Filter
                    .Where(i => i.PasswordHash).IsNotNull()
                    .And(i => i.LastLoginDate).GreaterThanOrEqualTo(pastWeek);
               searchDefinition.Sort
                    .AscendingBy(i => i.LastName)
                    .AscendingBy(i => i.FirstName);

               // Perform the search
               var searchResults = new Searcher<User>(dbContext.Users).Search(searchDefinition);
               return searchResults.ResultSet;
          }
     }
}
```