First of all you will need to install the library, more info [here](Installation).

First of all we will enlight things about models.

The library defines the IGDB API models in the namespace `IGDB.DotNet.Models`. Those, witch will be refered as **API models** are the endpoints defined by the IGDB API, [here](https://api-docs.igdb.com/#endpoints).

Those models are the one to be used when **instantiating** the [IgdbClient&lt;T&gt;](IgdbClient-Class.md) class.

In you application you will have your own models, refered as **Client models** and defined within you application namespace, ie : `YourApplication.Models`.

Those **client models** will the the counterparts for your application of the **API models**.

They may differe from the API models as you will not need every properties.

For example we will user this client model for games :

```csharp
namespace YourApplication.Models
{
    public class GameClient
    {
        public string Name { get; set; }

        public string Slug { get; set; }
    }
}
```

We will also need to create a configuration class extending the [IIgdbClientConfiguration](IIgdbClientConfiguration-Interface) interface :

```csharp
using IGDB.DotNet.Client.Configuration;

namespace YourApplication
{
    public class IgdbConfiguration : IIgdbClientConfiguration
    {
        public Uri IgdbUrl => new Uri("https://api-v3.igdb.com");

        public string UserToken => "YourIGDBApiUserKey"
    }
}
```

It's time to install the library

Once the library is installed, add this includes where you need to reference it :

```csharp
using IGDB.DotNet.Client; // The namespace to the client class
using IGDB.DotNet.Models; // The namespace to the API models
```

Lets create our instance of [IgdbClient&lt;T&gt;](IgdbClient-Class)

```csharp
var client = new IgdbClient<IGDB.DotNet.Models.Game>(new IgdbConfiguration());
```

> **Note :** To instanciate the client we use the **API model** `Game` class. This class will be used in every predicate the [RequestBuilder&lt;T&gt;](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder-Class) class will need for most of its methods.


Then lets prepare the query :

```csharp
builder.Query(builder =>
    builder
        .Select(game => new {
            game.Name,
            game.Slug
        })
        .Where(
            game.Name.StartsWith(
                "Worms",
                StringComparison.InvariantCultureIgnoreCase
            )
        )
        .OrderBy(
            game.CreatedAt
        )
        .Take(20)
        .Skip(0);
);
```

A little bit of explainations :

The [Select(Expression&lt;Func&lt;T, object&gt;&gt;)](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder.Select-Method#selectexpressionfunct-object-predicate), [Where(Expression&lt;Func&lt;T, bool&gt;&gt;)](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder.Where-Method#whereexpressionfunct-bool-predicate) and [OrderBy(Expression&lt;Func&lt;T, object&gt;&gt;)](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder.OrderBy-Method#orderbyexpressionfunct-object-predicate) methods receive predicates as parameter. Those predicates uses the **API model** type passed as generic of the `IgdbClient` contructor.

Concerning the [Select](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder.Select-Method) method, a simpler variant would be to use the [Select<TSelect>()](https://github.com/Kuchulem/Apicalypse.DotNet/wiki/RequestBuilder.Select-Method#selecttselect) overload.

With this variant, the `TSelect` generic type should receive the **client model** class the will receive the data. The public properties of the class passed as type parameter `TSelect` will be used to list the selected fields.

```csharp
builder.Query(builder =>
    builder
        .Select<GameClient>()
        .Where(
            game.Name.StartsWith(
                "Worms",
                StringComparison.InvariantCultureIgnoreCase
            )
        )
        .OrderBy(
            game.CreatedAt
        )
        .Take(20)
        .Skip(0);
);
```

Here the `GameClient` class exposes two public properties : `Name` and `Slug`. Therefore the result will be the same as above.

In both exameples the Apicalypse query body will be :

```
select name,slug;
where name ~ "Worms"*;
sort created_at;
limit 20;
offset 0;
```

Once the query is prepared, you only have to call the API with your own HTTP client :

```csharp
IEnumerable<GameClient> results;

using(var httpClient = new HttpClient())
{
    results = await client.Call<GameClient>(httpClient);
}

foreach(var result in results)
    Consolse.WriteLine($"{result.Name} - {result.Slug}");
```

*Et voilà*!

You will find a lots more information about the request builder in the [Apicalypse.DotNet wiki](https://github.com/Kuchulem/Apicalypse.DotNet/wiki).
