First you need to install packages: 
```
Install-Package Fody
Install-Package AnchorModeling.Fody
Install-Package AnchorModeling.Libraries
```
Make sure the **FodyWeavers.xml** file is added:
```xml
<Weavers xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="FodyWeavers.xsd">
  <AnchorModeling />
</Weavers>
```