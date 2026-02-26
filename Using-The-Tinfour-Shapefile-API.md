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
of multiple separate data files. These files must appear in the same folder (or directory)
and are all given with the same basename (MorrisonPolygon.shp,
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

Once the shoreline constraints are in place, the Tinfour IncrementalTin instance
is ready to accept vertices for the interior of the lake.  For this example,
we use the ShapefileReader class to extract one record at a time. The MorrisonContour
shapefile gives contours as polyline features (a sequence of connected points).
For our purposes, we just want the coordinates for individual points so that
we can form Tinfour Vertices and add them to the Delaunay triangulation.
The code is a bit more complicated than the example above, but still relatively
straightforward:

```
    // Read the vertices form the contour file.  Add the vertices
    // to the Delaunay triangulation.  Also read the text from the prj file.
    try (var reader = new ShapefileReader(inputContoursShapefile);
         DbfFileReader dbfReader = reader.getDbfFileReader()) {

      // The element prjText is defined as a class member. It will
      // be needed to create a .prj file when writing the results later on.
      prjText = reader.getPrjContent();

      // Some shapefiles give 2D geometries (x and y coordinates)
      // while others have an additional z value (x, y, and z).
      // We need to know how many coordinate values there are per point
      // so that we can compute the index to access the array of coordinates.
      // The ShapefileType enumerated type has a method that lets us know
      // whether z coordinates are present.
      ShapefileType shapefileType = reader.getShapefileType();
      boolean hasZ = shapefileType.hasZ();
      int coordinatesPerVertex = hasZ ? 3 : 2;

      // The DbfFileReader class lets us access the metadata from the .dbf file.
      // An instance of DbfField can be used to access the data for an attibute.
      DbfField depthField = dbfReader.getFieldByName(contourDbfFieldName);

      // We are now ready to read the file one record at a time.
      // Because the file gives contours, each record will include multiple points
      ShapefileRecord record = null;  // a reusable object to accept content
      int kVertex = 0;
      while (reader.hasNext()) {
        // On the first read operation, record object will be null but will be
        // replaced by a new instance created by the reader.  On all
        // subsequent calls, it will be reused.
        record = reader.readNextRecord(record);

        // We want to get the depth value for the record and use it as
        // the z coordinate when constructing vertices.
        dbfReader.readField(record.recordNumber, depthField);
        double z = depthField.getDouble();
        for (int i = 0; i < record.nPoints; i++) {
          int xyzIndex = i * coordinatesPerVertex;
          double x = record.xyz[xyzIndex];
          double y = record.xyz[xyzIndex + 1];
          Vertex v = new Vertex(x, y, z, kVertex++);
          tin.add(v);
        }
      }
    }

    return tin;
}
```

## Text for the Map Projection (prjText)
In the code above, the ShapefileReader was used to extract the content
of the .prj file. Shapefiles use .prj files (projection files) to store a text based description of the
map projection that is used to tranform the coordintes in the shapefile
to geographic (latitude and longitude) coordinates and _vice versa_.
The definition for projection files is well beyond the scope of both
these notes and Tinfour itself. But we will need create a .prj file when
writing our output to a new shapefile. We can do this by simply copying
the content of the source .prj and adding it to our output. So the Tinfour
utilities give us the ability to transcribe .prj files even if they
do not implement the ability to understand them.

Just as a reference, the following text shows the content of the MichiganContours.prj file.
The example code handles this information behind-the-scenes so that you do not
have to deal with it unless you have specific requirements to do so.

```
PROJCS["NAD_1983_StatePlane_Michigan_South_FIPS_2113_Feet_Intl",
      GEOGCS["GCS_North_American_1983",
             DATUM["D_North_American_1983",SPHEROID["GRS_1980",6378137.0,298.257222101]],
                 PRIMEM["Greenwich",0.0],UNIT["Degree",0.0174532925199433]],
                 PROJECTION["Lambert_Conformal_Conic"],
                 PARAMETER["False_Easting",13123359.58],
                 PARAMETER["False_Northing",0.0],
                 PARAMETER["Central_Meridian",-84.3666666666667],
                 PARAMETER["Standard_Parallel_1",43.6666666666667],
                 PARAMETER["Standard_Parallel_2",42.1],
                 PARAMETER["Latitude_Of_Origin",41.5],UNIT["foot",0.3048]]
```

# Writing a Delaunay Triangulation to a Shapefile

The first step in using the ShapefileWriter class to write content to a shapefile
is to create a specification describing the structure of the file and providing
metadata elements for the sidecar files (.prj and .dbf).

>  More text coming


```
  void writeShapefile(File outputShapefile, IncrementalTin tin) throws IOException {
  
    ShapefileWriterSpecification spec = new ShapefileWriterSpecification();
    spec.setShapefileType(ShapefileType.PolyLine);
    spec.setShapefilePrjContent(prjText);
    spec.addIntegerField("shoreline", 1);

    try (ShapefileWriter writer = new ShapefileWriter(outputShapefile, spec)) {
      double[] xyz = new double[4];

      // loop on all edges in the Delaunay. Those that are inside the
      // constrained region are written to the output file.
      for (IQuadEdge edge : tin.edges()) {
        if (edge.isConstraintRegionMember()) {
          Vertex A = edge.getA();
          Vertex B = edge.getB();
          xyz[0] = A.getX();
          xyz[1] = A.getY();
          xyz[2] = B.getX();
          xyz[3] = B.getY();
          ShapefileRecord record = writer.createRecord();
          record.addPolyLine(2, xyz);
          if (edge.isConstrained()) {
            writer.setDbfFieldValue("shoreline", 1);
          } else {
            writer.setDbfFieldValue("shoreline", 0);
          }
          writer.writeRecord(record);
        }
      }
    } // end of try-with-resources block

  }
 ```



# References
Michigan Department of Natural Resources [DNR]. (2023, September 8). Inland Lake Contours
[https://gis-michigan.opendata.arcgis.com/datasets/midnr::inland-lake-contours/about](https://gis-michigan.opendata.arcgis.com/datasets/midnr::inland-lake-contours/about).


Michigan Department of Natural Resources [DNR]. (2024, April 4). Lake Polygons
[https://gis-michigan.opendata.arcgis.com/datasets/Michigan::lake-polygons/about](https://gis-michigan.opendata.arcgis.com/datasets/Michigan::lake-polygons/about
)


