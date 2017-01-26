UCVM support tiling multiple CVMS together. Tiling specified a query order for the program. The ucvm_query interface will try to retrieve material properties from each specified CVM, in the order given. As each CVM is queried, UCVM returns material properties from the first model that defines properties for the specified location. 

### Show that Lemore returns different Material properties based on tiling order
A point (Lemore) is a location where three models overlap, CVM-S, CVM-H, and cencal. Call ucvm_query using model tiling format, and show that the material properties are returned from the first model in the list.

### Add a 1D background model to CVM-S4.26 using tiling
1D model tests for CVM-S4.26 show it has no background model. It is undefined outside a specific region. Configure a ucvm_query command, tiling this model with a 1D model and show that material properties are returned for points where they are not defined for just CVM-S4.26.

### Show model order impacts tiled query results
Query for a point with models in one order, then query the same point with models in a differnt order, and show the the properties changed depending on the models tile order