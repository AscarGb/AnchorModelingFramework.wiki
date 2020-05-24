### Quick start tutorial

The example uses visual studio 2019

First you need to create a database model as in [this example](https://github.com/AscarGb/AnchorModelingFramework/tree/master/Examples/AnchorModelingExample/AnchorModelingExample.Models)

Next install the following packages:
```xml
<ItemGroup>
    <PackageReference Include="AnchorModeling.Fody" Version="0.9.5" />
    <PackageReference Include="AnchorModeling.Libraries" Version="0.9.5" />
    <PackageReference Include="Fody" Version="6.1.1">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.EntityFrameworkCore" Version="3.1.3" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="3.1.3" />   
  </ItemGroup>
```
Add **AnchorModeling** Plugin to **FodyWeavers.xml**

```xml
<?xml version="1.0" encoding="utf-8"?>
<Weavers xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="FodyWeavers.xsd">
  <AnchorModeling />
</Weavers>
```