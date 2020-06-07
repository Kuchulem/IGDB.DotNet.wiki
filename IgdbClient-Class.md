> Namespace : `IGDB.DotNet.Client`<br/>
> Inheritance : [Object](https://docs.microsoft.com/fr-fr/dotnet/api/system.object?view=netstandard-2.1) -> IgdbClient&lt;T&gt;

The entry point of the library, provides methods to prepare the query and call the IGDB API with that query.

```csharp
IgdbClient<T>(IIgdbClientConfiguration);
```

### Type parameters

`T`

The IGDB API model class from the [IGDB.DotNet.Models](IGDB-Models) namespace that will be targeted by the query.

### Constructors

| Constructor | Description |
| -- | -- |
| [IgdbClient<T>(IIgdbConfiguration)](#igdbclienttiigdbconfiguration-constructor) | Default constructor |

#### IgdbClient<T>(IIgdbConfiguration) Constructor

Creates an instance of the client with a configuration containing the API url and the user token.

##### parameters

`configuration` [IIgdbConfiguration](IIgdbConfiguration-Interface)

The configuration that contains the URL to the API and the user token to authenticate the user.

### Properties

*No public property available for that class*

### Methods

| Method | Description |
| -- | -- |
| [Query(Action<RequestBuilder<T>>)](IgdbClient.Query-Method) | Method to prepare the query that will be sent to the API. |
| [Call<TResult>(HttpClient)] | Method that sends the query to the API and gather the results |
