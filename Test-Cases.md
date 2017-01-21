1. Show that querying a model through UCVM returns same material properties as the models standard interface.
At least three of the supported CVM models (CVM-S4, CVM-H, and Cencal) have standard query interface. Users can query these models directly, or through the UCVM interface. We want to show that the UCVM interface returns the same material properties, for a given lat/lon/depth(elev) as the native interface for these models. We will show this by selecting a small set of query points for each model, building the models, querying them through their native interfaces, then querying them through the UCVM interface.

2. Show that each UCVM model returns values within its defined geographical region.

3. Show that topography and vs30 values are defined in California area, and are not defined outside that region.

4. Show that tiling of models works.
