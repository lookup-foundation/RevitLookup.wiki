RevitLookup allows you to add new methods from the API and other libraries using extensions. Extensions are usually used to add additional functions to the Revit user interface,
which simplifies working with the API.

The table below lists the extensions that are available in RevitLookup:

Type
Extension
Source
Description

| Type                                       | Extension         | Source                                                                                            | Description                                               |
|--------------------------------------------|-------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| Autodesk.Revit.DB.Element                  | CanBeMirrored     | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#element-extensions)   | Determines whether element can be mirrored                |
| Autodesk.Revit.DB.Element                  | GetJoinedElements | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#element-extensions)   | Returns all elements joined to given element              |
| Autodesk.Revit.DB.Parameter                | AsBool            | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#parameter-extensions) | Provides access to the boolean value within the parameter |
| Autodesk.Revit.DB.Parameter                | AsColor           | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#parameter-extensions) | Provides access to the Color within the parameter         |
| Autodesk.Revit.DB.HostObject               | GetBottomFaces    | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#host-extensions)      | Returns the bottom faces for the host object              |
| Autodesk.Revit.DB.HostObject               | GetTopFaces       | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#host-extensions)      | Returns the top faces for the host object                 |
| Autodesk.Revit.DB.HostObject               | GetSideFaces      | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#host-extensions)      | Returns the major side faces for the host object.         |
| Autodesk.Revit.DB.ExtensibleStorage.Schema | GetElements       | RevitLookup                                                                                       | Returns all elements matched to this schema               |
