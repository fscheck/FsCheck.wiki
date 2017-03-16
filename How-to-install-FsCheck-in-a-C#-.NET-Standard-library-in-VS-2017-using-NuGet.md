Putting together:
https://github.com/fsharp/fsharp/issues/642
https://gist.github.com/enricosada/02558b8962511e33f56b9d3b31fe8a7b
https://docs.microsoft.com/en-us/dotnet/articles/core/tools/project-json-to-csproj

It seems that the following works to get a C# .NET Standard project in VS2017 to reference one of FsCheck's PCL profiles (at least it installs the package, haven't run anything yet):

- Create a new C# project of type .NET Standard
- Add the below to the csproj
```
<PropertyGroup>
    <PackageTargetFallback>portable-net45+win8+wp8+wpa81</PackageTargetFallback>
  </PropertyGroup>
```
- Install FsCheck as usual via the NuGet package manager

It should install one of FsCheck's portable profiles (along with FSharp.Core). 

This won't work for FsCheck.Xunit or NUnit as those don't ship with portable profiles.