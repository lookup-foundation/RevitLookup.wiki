RevitLookup allows you to add new methods from the API and other libraries using extensions. Extensions are usually used to add additional functions to the Revit user interface,
which simplifies working with the API.

Note: The available extensions may vary depending on the version of RevitLookup you are using.

The table below lists the extensions that are available in RevitLookup:

| Type                                       | Extension                    | Description                                                  | Source                                                                                                                                 |
|--------------------------------------------|------------------------------|--------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Autodesk.Revit.DB.Element                  | CanBeMirrored                | Determines whether element can be mirrored                   | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#element-extensions)                                        |
| Autodesk.Revit.DB.Element                  | GetJoinedElements            | Returns all elements joined to given element                 | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#element-extensions)                                        |
| Autodesk.Revit.DB.Parameter                | AsBool                       | Provides access to the boolean value within the parameter    | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#parameter-extensions)                                      |
| Autodesk.Revit.DB.Parameter                | AsColor                      | Provides access to the Color within the parameter            | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#parameter-extensions)                                      |
| Autodesk.Revit.DB.Parameter                | GetAssociatedFamilyParameter | Gets the associated family parameter of an element parameter | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/RevitLookup/Core/ComponentModel/Descriptors/ParameterDescriptor.cs) |
| Autodesk.Revit.DB.HostObject               | GetBottomFaces               | Returns the bottom faces for the host object                 | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#host-extensions)                                           |
| Autodesk.Revit.DB.HostObject               | GetTopFaces                  | Returns the top faces for the host object                    | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#host-extensions)                                           |
| Autodesk.Revit.DB.HostObject               | GetSideFaces                 | Returns the major side faces for the host object.            | [Nice3point.Revit.Extensions](https://github.com/Nice3point/RevitExtensions#host-extensions)                                           |
| Autodesk.Revit.DB.ExtensibleStorage.Schema | GetElements                  | Returns all elements matched to this schema                  | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/RevitLookup/Core/ComponentModel/Descriptors/ScemaDescriptor.cs)     |
| Autodesk.Revit.DB.Category                 | GetElements                  | Returns all elements matched to this category                | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/RevitLookup/Core/ComponentModel/Descriptors/CategoryDescriptor.cs)  |
