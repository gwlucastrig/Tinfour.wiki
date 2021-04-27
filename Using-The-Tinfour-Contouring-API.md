**Under Construction:  Additional content coming soon**

# Introduction
The Tinfour contouring package provides the ability to create contour elements from Delaunay triangulations.
It produces contours directly from the triangulated mesh structure. Intermediate forms such as grids (rasters)
are not required. Because the Tinfour implementation operates directly over the source data, it avoids the overhead
and possible loss of accuracy that result from algorithms that involve interpolating unstructured data
into a grid before contouring.

<img align="right" width="500" height="638" src="images/TinfourContouring/SvmArbuckleContour.png">
Referring to the figure to the right, note that a contouring operation can produce both contour lines and
polygons constructed from those lines.  The Tinfour implementation refers to these polygons as contour regions.
Both contours and regions are produced by the constructor for the ContourBuilderForTin class.

&nbsp;<br>
The steps for creating a set of contour objects are as follows:

1. Identify a set of sample points giving measurements of a surface taken at arbitrary positions. Such collections of sample points are often referred to as "unstructured data" or "scattered data sets".
2. Create a Tinfour incremental TIN (Delaunay triangulation) instance. Populate the TIN using the sample points from step 1 as vertices.
3. Use the TIN as an input into Tinfour's ContourBuilderForTin class (the "builder").  Specify values for the desired contours (e.g. the "z values" for the contours). All contour-producing operations are performed by the ContourBuilderForTin class' constructor.
4. Extract the resulting contours and contour regions from the builder and use them for rendering or analysis operations.

The following code example shows how the steps described above could be embodied by a Java application.  There are, of course, many ways of using the contour elements. For clarity, this example sticks to a simple approach.

    // Obtain a list of vertices from an appropriate data source
    // and incorporate them into a Triangulated Irregular Network (TIN).
    List<Vertex> vertices = obtainVertices();  // an arbitrary source of data
    IncrementalTin tin = new IncrementalTin(1.0f);
    tin.add(vertices, null);

    // Find the limits of the data and use it to pick contour values.
    // There are many different ways to make this selection.
    // This example assumes a fixed contour spacing of 10 units
    // and uses a convience method from the ContourUtilities class
    // to pick evenly spaced intervals.
    double zMin = getMinValue(vertices);
    double zMax = getMaxValue(vertices);
    double[] zContour
      = ContourUtilities.computeContourValues(zMin, zMax, 10.0);

    // Construct an instance of ContourBuilderForTin.  The constructor
    // will produce the contours and, optionally, the contour regions.
    // The elements can be obtained using "get" methods as shown below.
    boolean enableRegions = true;
    ContourBuilderForTin builder
      = new ContourBuilderForTin(tin, null, zContour, enableRegions);
    List<Contour> contours = builder.getContours();
    List<ContourRegion> regions = builder.getRegions();

    // The RenderingSurfaceAid is just a utility for preparing a
    // buffered image and an affine transform that can map the Cartesian
    // coordinates for the input Vertices to pixel coordinates.
    // In this case, the width and height of the output image are arbitrary
    int imageWidth = 800;
    int imageHeight = 600;
    int imagePadding = 5;
    Rectangle2D r2d = tin.getBounds();  // extent of input vertices
    double x0 = r2d.getMinX();
    double y0 = r2d.getMinY();
    double x1 = r2d.getMaxX();
    double y1 = r2d.getMaxY();

    // The RenderingSurfaceAid will compute scaling and coordinate mapping
    // based on the parameters we gave it and the range of the input coordinates.
    // Internally, it will create graphics resources for our use.
    // Again, we note that the rendering surface aid is used here as a convenience,
    // but application code is free to use whatever approach best meets its requirements.  
    RenderingSurfaceAid rsAid = new RenderingSurfaceAid(
      imageWidth, imageHeight, imagePadding, x0, y0, x1, y1);
    rsAid.fillBackground(Color.white);
    BufferedImage bImage = rsAid.getBufferedImage();
    Graphics2D g2d = rsAid.getGraphics2D();
    AffineTransform af = rsAid.getCartesianToPixelTransform();

    // Plot the contours.
    // Both the Contour and ContourRegion classes have methods that
    // map the Cartesian coordinate of the contours to pixel coordinates
    // based on a specified AffineTransform. In this case, we use getPath2D
    // which uses the contour to produce a Java Path2D object suitable
    // for plotting.
    g2d.setColor(Color.black);
    for (Contour c : contours) {
      Path2D path = c.getPath2D(af); // transforms Cartesian contours to pixels.
      g2d.draw(path);
    }

    // For this example, we output the image to an example file.
    File outputFile = new File("ExampleOutput.png");
    ImageIO.write(bImage, "PNG", outputFile);

## Styling and Color ##
Text to follow

## Filtering and Data Simplification ##
Text to follow