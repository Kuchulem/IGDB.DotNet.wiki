Defines the query statements to be sent to the API endpoint.

## Overloads

| Method | Description |
| -- | -- |
| [Query(Action&lt;RequestBuilder&lt;T&gt;&gt;)](#queryactionrequestbuildert) | Defines the query statements to be sent to the API endpoint. |

## Query(Action&lt;RequestBuilder&lt;T&gt;&gt;)

Defines the query statements to be sent to the API endpoint.

### Parameters

`query` [Action](https://docs.microsoft.com/fr-fr/dotnet/api/system.action-1?view=netstandard-2.1)&lt;[RequestBuilder](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder-Class)&lt;[T](IgdbClient-Class#type-parameters)&gt;&gt;

An action that provides a [RequestBuilder](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder-Class) from [Apicalypse.DotNet](https://github.com/Kuchulem/Apicalypse.DotNet/wiki) library.

### Returns

[IgdbClient&lt;T&gt;](IgdbClient-Class)

The IgdbClient to chain the methods.

### Example

For a full documentation about the `RequestBuilder` see the wiki of `Apicalypse.DotNet` library [here](https://github.com/Kuchulem/Apicalypse.DotNet/wiki)

We use the `IGDB.DotNet.Models.Game` API model class as endpoint (`games`).

The *client* counterpart of the API `Game` class will be :

```csharp
namespace YourApplication.Models
{
    public class GameClient
    {
        public string Name { get; set; }
    }
}
```

We will search for games with `Name` starting by "Worms" and sort them by `CreatedAt`

```csharp
var client = IgdbClient<IGDB.DotNet.Models.Game>(igdbConfiguration);

client
    .Select<YourApplication.Models.GameClient>() // will select only the public properties from your client model
    .Where(game => game.Name.StartsWith("Worms", StringComparisonInvariantCultureIgnoreCase)) // the "game" parameter is of Type IGDB.DotNet.Models.Game (the generic to build client)
    .OrderBy(game => game.CreatedAt) // sorts on sheet creation date
    .Take(20) // pagination limit
    .Skip(0); // pagination offset
    
```

The resulting query passed to the HTTP request to the API in Apicalypse query language will be :

```
fields name;
where name ~ "Worms"*;
sort created_at;
limit 20;
offset 0;
```
