Sends a query defined with the [IgdbClient&lt;T&gt;](IgdbClient-Class)[Query()](IgdbClient.Query-Method) to the API.

## Overloads

| Method | Description |
| -- | -- |
| [Call&lt;TResult&gt;(HttpClient)](#calltresulthttpclient) | Sends a query defined with the [IgdbClient&lt;T&gt;](IgdbClient-Class)[Query()](IgdbClient.Query-Method) to the API. |

## Call&lt;TResult&gt;(HttpClient)

Sends a query defined with the [IgdbClient&lt;T&gt;](IgdbClient-Class)[Query()](IgdbClient.Query-Method) to the API.

### Type parameters

`TResult`

The *client* model class to use when deserializing the results from the HTTP response.

### Parameters

`httpClient` [HttpClient](https://docs.microsoft.com/fr-fr/dotnet/api/system.net.http.httpclient?view=netstandard-2.1)

The http client to use when calling the API. The API URL and `user-key` header will be set by the library 

### Returns

[Task](https://docs.microsoft.com/fr-fr/dotnet/api/system.threading.tasks?view=netstandard-2.1)&lt;[IEnumerable]([link](https://docs.microsoft.com/fr-fr/dotnet/api/system.collections.generic.ienumerable-1?view=netstandard-2.1))&lt;TResult&gt;&gt;

The list of results from the query. 

### Example

Let's call the API with the query from the example in [IgdbClient&lt;T&gt;](IgdbClient-Class).[Query()](IgdbClient.Query-Method#example). 

```csharp
var client = new IgdbClient(igdbConfiguration);

// prepare the query

IEnumerable<YourApplication.Models.GameClient> results;

using(var httpClient)
{
    results = await client.Call(httpClient);
}

foreach(var result in results)
{
    Console.WriteLine($"{result.Name}");
}

```

result

## Method&lt;T&gt;()

Description

### Type Parameters

`T`

Description

### Returns

[Type](link)

Description

### Example

Description

```csharp
// Example
```

Result
