>  **Under Construction:** More content coming soon

# Introduction

Many interesting applications for the Delaunay triangulation involve geophysical data.
And although Tinfour is not a Geographic Information System (GIS), it does support
logic for reading and writing industry standard _shapefile_ formatted data products.
Utilities for accessing shapefiles are included as part of the TinfourGIS
module. In this wiki article, we will provide examples of how to use the Tinfour
shapefile access tools. The primary shapefile classes, which are implemented in
the org.tinfour.gis.shapefile package, are given below:

*  ShapefileReader
*  ShapefileWriter

Interested readers can also look at the code for the following utilities which
use the ShapefileReader class. They are implemented as part of the 
org.tinfour.gis.utils package:

*  VertexReaderShapefile
*  ConstraintReaderShapefile

Both of these utility classes are used in the Tinfour Viewer application and in other
Tinfour demostration code.

For this wiki article, we created a simple application that reads a pair of shapefiles
and uses them to create a new shapefile that contains a Delaunay triangulation
derived from their content. The first input shapefile uses a polygon geometry to define
the overall area of a lake or pond. The second shapefile uses a polyline geometry
to give depth contours within the body of water.

The figure below shows the results from the application.  The image was captured using
the free [QGIS](https://qgis.org/) program to plot the output shapefiles over an Open Street Map (OSM) background.
We could have used any body of water for which we could find appropriate data. For this article, 
we chose Morrison Lake, a 332 acre (132 hectare) lake located in Ionia County, Michigan, USA.


[[images/ShapefileAccessUtilities/MorrisonLakeDelaunay.png]]

