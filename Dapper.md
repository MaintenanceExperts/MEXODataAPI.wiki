Dapper makes it easy to correctly parameterize queries, easily execute queries and turn results into objects. It does so efficiently and in easy to understand and execute code.

Here are a few examples of Dapper used within the MEX API:

## Async Dapper Query
In this example we look at an Asyncrounous Dapper query that returns a list of type T

```
public async Task<List<T>> DynamicQueryAsync<T>(string query)
        {
            StringContent httpContent = CreateHttpStringContent(query);

            try {
                HttpResponseMessage response = await HttpClient.PostAsync($"{BaseURL}/API/DataAPI/PerformAction?ActionType=OData&ActionName=DapperQuery", httpContent).ConfigureAwait(continueOnCapturedContext:false);
                string result =  await response.Content.ReadAsStringAsync();
                result = RemoveXMLTags(result);

                return (JsonConvert.DeserializeObject<List<T>>(result));
            } catch (Exception e) {
                ThrowException(e);
                return null;
            }
        }

```
## Running a Query with Dapper
Async dapper query that returns the response and does no type casting or de serialisation. This is good if you don't want to do anything with the return and just run a query (Updates/Deletes/Inserts)
```
public async Task<HttpResponseMessage> DynamicQueryAsync(string query)
        {
            StringContent httpContent = CreateHttpStringContent(query);

            try {
                return await HttpClient.PostAsync($"{BaseURL}/API/DataAPI/PerformAction?ActionType=OData&ActionName=DapperQuery", httpContent).ConfigureAwait(continueOnCapturedContext: false);
            } catch (Exception e) {
                ThrowException(e);
                return null;
            }
        }
```
