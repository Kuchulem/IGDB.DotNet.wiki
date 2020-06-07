IGDB provides a lot of models to query its API. Thos models are listed in the endpoints section of their documentation, [here](https://api-docs.igdb.com/#endpoints).

The `IGDB.DotNet.Client` library comes with definitions for all those models in the `IGDB.DotNet.Models` namespace.

For the detail of the classes contents, see the [IGDB API documentation](https://api-docs.igdb.com/#endpoints).

> **Note :** remember that the properties are in pascal case in the library but in snake case in the API.

The classes where easily created thanks to the work they made creating the [protobuff file](https://api-docs.igdb.com/#protobuf-file).

All endpoint classes defined in the `IGDB.DotNet.Models` namespace implements the same interface `tNet.Models.IEndpoint`.