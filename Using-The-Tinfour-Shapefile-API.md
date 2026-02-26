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


# The Data
The shapefiles for Morrison Lake was obtained from the Michigan Department of Natural Resources (DNR)
_Inland Lake Contours_ (DNR, 2023) and _Lake Polygons_ (DNR, 2024) data sets. These data sets include
information for the entire state. So to prepare them for processing, we used the QGIS tool to extract just
the Morrison Lake features. Water depth contours are given at 5 foot intervals. Both products use
a _projected coordinate system_ (i.e. a Cartesian coordinate system rather than latitude and longitude).
Position data is scaled to feet using the Michigan State Plane Coordinate System 2022 
(ESPG:3078 Michigan Oblique Mercator).  In effect, this means that if a pair of points appear
10 feet apart on the Earth's surface, the computed distance between their respective
coordinates would also be close to 10 feet.

## The Organization of a Shapefile
The term "shapefile" is a bit misleading since a shapefile project actually consists
of multiple separate data files all given with the same basename (MorrisonPolygon.shp,
MorrisonPolygon.dbf, etc.).  The file name suffix (extention) indicates the kind
of content stored in each.

| Suffix | Deascription                                           |
| ------ | ------------------------------------------------------ |
| .shp   | Shape geometry, one record per feature                 |
| .dbf   | Metadata attributes for each feature                   |
| .shx   | An index file for accessing records in random order    |
| .prj   | Projected coordinate system definition, formatted text | 

The geometry file consists of variable-length records containing the geometry of
the data. For each record, there is a corresponding fixed-length record
in the .shx and .dbf files.  The metadata in the .dbf file is used
to carry supporting information such as depth or elevation, surface
characteristics, human population density, or other non-geographic
elements.  The .shx files provide an geo-referenced index that can
be used to expedite rendering and analysis operations.

## Depth Contours versus Soundings
When building a Delaunay triangulation, we are actually interested in point features
rather than contours.  So we would have preferred an input data set that consisted
of soundings (point depth measurements) rather than contours.  Unforunately,
most of the available lake data on the Internet is available in contour form
rather than soundings. Naturally, we have to work with what we've got.
So for this example, we extracted the point coordinates that made up the contours
to build vertices for the interior of our Delaunay triangulation.

# The Application
Our example application was implemented as a class named TinfourShapefilesExample.
The code for the main method follows:
```
public class TinfourShapefilesExample {

  public static void main(String[] args) throws IOException {

    File inputPolygon = new File("MorrisonPolygon.shp");
    File inputContours = new File( "MorrisonContours.shp");
    File outputShapefile = new File(outputFolder, "MorrisonDelaunay.shp");
    String depthField = "depth";  // the name of the depth-attributes for contours

    TinfourShapefilesExample example = new TinfourShapefilesExample();

    IncrementalTin tin = example.readShapefiles(inputPolygon, inputContours, depthField);
    example.writeShapefile(outputShapefile, tin);
  }
```
For this example, we _hard wired_ the file names for our input and output files.
The name of the attribute for contour depths was obtained by inspecting the
source files using the QGIS Geographic Information System utility.
In normal practice, we would have coded a more general solution that would operate
on other resources. But adding the extra code to do so would have cluttered our
example.

## Reading the Shapefiles and Building the Delaunay Triangulation
The input-polygon shapefile provides the defining polygon for Morrison lake.
We use that input as a contraint to create a [Constrained Delaunay Triangulation](https://gwlucastrig.github.io/TinfourDocs/DelaunayIntroCDT/index.html).
Tinfour's ConstraintReaderShapefile utility encapsulates a lot of the details and allows
use to initialize the Delaunay triangulation with relatively simple code 

```
IncrementalTin readShapefiles(
    File inputPolygonShapefile,
    File inputContoursShapefile,
    String contourDbfFieldName) throws IOException {

    // Load the polygon constraints defining the shoreline and area of coverage
    // for the lake or pond
    List<IConstraint> constraints;
     try(var constraintReader = new ConstraintReaderShapefile(inputPolygonShapefile)){
       constraints = constraintReader.read();
     }

     // Store the constraints in a Delaunay triangulation
     // (also called a "triangulated irregular network", or TIN).
     IncrementalTin tin = new IncrementalTin(1.0);
     tin.addConstraints(constraints, true);
```