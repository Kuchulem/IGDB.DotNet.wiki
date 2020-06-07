Tho install the library you can add it as a nuget package (recommended) or as an embeded project by getting the source.

## Nuget Package

This is the *recommended* method.

Choose **one** of the above methods.

### Visual studio GUI

1. Open the package manager for your project (or your solution if you need to install the library on multiple projects : right click -> `manage nuget packages`
2. In the `Install` tab, use the search input and type `IGDB.DotNet.Client`
3. (if you are on the solution's package manager) select the projects on witch you want to install the lib in the right panel
4. Click on install in the right panel

### Packagre reference

In the `.csproj` file of your project :

```xml
<PackageReference Include="IGDB.DotNet.Client" Version="1.0.0-beta01" />
```

### Using the command line

Open your package manager console *Tools > Options > NuGet Package Manager > Package Sources*

#### Package manager

latest stable

```ps
Install-Package IGDB.DotNet.Client
```

particular version

```ps
Install-Package IGDB.DotNet.Client -Version 1.0.0-beta01
```

#### .Net CLI

```ps
dotnet add package IGDB.DotNet.Client
```

Particular version

```ps
dotnet add package IGDB.DotNet.Client --version 1.0.0-beta07
```

## From the source

This is not recommended, unless ou want to edit the lib (please contribute) or need debugging.

Clone the repository :

```sh
git clone git@github.com:Kuchulem/IGDB.DotNet.git
```

Add the project to your solution in VisualStudio and add a reference to it in your own project.

If you prefere command line :

Add it to your solution

```sh
dotnet sln add ~/source/IGDB.DotNet/IGDB.DotNet.Client.csproj
```

Add a reference to the library

```sh
dotnet add Contoso.MyProject/Contoso.MyProject.csproj reference IGDB.DotNet/IGDB.DotNet.Client.csproj
```
