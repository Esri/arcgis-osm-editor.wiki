# 10.3 and 10.2.2 Update
## Tool Use Change
* **For Workflows where you plan to upload data back to OSM**, you must first run the "Add OSM Editor Extension" tool on your three OSM feature classes in your feature dataset before editing, and then using the "Upload to OSM" tool. If you do not Add the OSM Editor Extension first, the editing workflow will not track the geometry of your edits.
* **Known limit on the "Load OSM File":** the OSM world dataset is so large now that the file geodatabase model is insufficient to store the planet dataset. Smaller geographies - continents, countries - are OK.

## Enhancements
* Updated Layer Symbolization option to better match openstreetmap.org styling. New symbolization files are installed in the \\ArcGIS\Desktop\ArcToolbox\Toolboxes\OSM_Layers_Renderer\Styles_LayerFiles directory.
* Feature Datasets created through the [Download Data from OSM](https://github.com/Esri/arcgis-osm-editor/wiki/Download-data-from-osm) workflows no longer require running the "Remove OSM Editor Extension" before using in an ArcMap environment that doesn't have this toolset installed.
* Modified the "Load OSM File" tool such that you can update the attribute table schema while you are loading the feature classes.	
* "Load OSM Diff Files"	tool optimized to run faster - uses an update cursor as opposed to the search and store mechanism.
* "Load OSM File" optimized to run faster and produce more useful polygons.

## Fixes
* Issue #35: During Download, extra layers are added to Table of Contents 
* Issue #36: Upload Tool - Login Credentials parameter is not visible
* Issue #40: problem with only_straight_on turn restriction
* Issue #58: Modified the file loader such that you can select attributes while you are downloading the feature classes
* Issue #76: Load OSM File: Move 'Select OSM Tag Keys (optional)' and rename in Tool Dialog