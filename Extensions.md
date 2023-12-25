RevitLookup allows you to add new methods from the API and other libraries using extensions. Extensions are usually used to add additional functions to the Revit user interface,
which simplifies working with the API.

Note: The available extensions may vary depending on the version of RevitLookup you are using.

The table below lists the extensions that are available in RevitLookup:

| Type       | Extension                    | Description                                                  | Source                                                                                                                                        |
|:-----------|------------------------------|--------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Element    | CanBeMirrored                | Determines whether element can be mirrored                   | [External](https://github.com/Nice3point/RevitExtensions#element-extensions)                                                                  |
| Element    | GetJoinedElements            | Returns all elements joined to given element                 | [External](https://github.com/Nice3point/RevitExtensions#element-extensions)                                                                  |
| Parameter  | AsBool                       | Provides access to the boolean value within the parameter    | [External](https://github.com/Nice3point/RevitExtensions#parameter-extensions)                                                                |
| Parameter  | AsColor                      | Provides access to the Color within the parameter            | [External](https://github.com/Nice3point/RevitExtensions#parameter-extensions)                                                                |
| Parameter  | GetAssociatedFamilyParameter | Gets the associated family parameter of an element parameter | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/source/RevitLookup/Core/ComponentModel/Descriptors/ParameterDescriptor.cs) |
| HostObject | GetBottomFaces               | Returns the bottom faces for the host object                 | [External](https://github.com/Nice3point/RevitExtensions#host-extensions)                                                                     |
| HostObject | GetTopFaces                  | Returns the top faces for the host object                    | [External](https://github.com/Nice3point/RevitExtensions#host-extensions)                                                                     |
| HostObject | GetSideFaces                 | Returns the major side faces for the host object.            | [External](https://github.com/Nice3point/RevitExtensions#host-extensions)                                                                     |
| Schema     | GetElements                  | Returns all elements matched to this schema                  | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/source/RevitLookup/Core/ComponentModel/Descriptors/ScemaDescriptor.cs)     |
| Category   | GetElements                  | Returns all elements matched to this category                | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/source/RevitLookup/Core/ComponentModel/Descriptors/CategoryDescriptor.cs)  |
| Color      | Name                         | Gets the exact or approximate name of the color              | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/source/RevitLookup/Core/ComponentModel/Descriptors/ColorDescriptor.cs)     |
| Color      | [Formats pack]               | Set of extensions for converting color to different formats  | [RevitLookup](https://github.com/jeremytammik/RevitLookup/blob/dev/source/RevitLookup/Core/ComponentModel/Descriptors/ColorDescriptor.cs)     |