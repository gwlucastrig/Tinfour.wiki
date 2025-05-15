**Under construction -- More content coming soon**

# Introduction
The RendererForTinInspection utility assists software development by producing diagnostic
images from Tinfour's Triangulated Irregular Network (TIN) classes
(in Tinfour, all TINs are proper Delaunay triangulations).  The utility is configured to illustrate
the structural elements of the TIN and provide visual insights into the way the software works.
The RendererForTinInspection utility is included in Tinfour’s _core_ module and can be
integrated into test and example applications with minimal effort.

The assist in understanding the use of the renderer class and the images it produces, you may find it helpful
to see our documentation for the concepts and data structures used in Tinfour. These concepts are described 
in detail in our document [Data Elements and Algorithms for the Tinfour Libary](http://gwlucastrig.github.io/Tinfour/doc/TinfourAlgorithmsAndDataElements.pdf "Data Elements and Algorithms").
You may also find it useful to see some of the other articles in this wiki, particularly the
[Tutorial Using Edge-Based Techniques](https://github.com/gwlucastrig/Tinfour/wiki/Tutorial-Using-Edge-Based-Techniques-Part-1  "Tutorial Using Edge-Based Techniques").

## What the renderer does

The figure below shows an example image created from a simple TIN that was built from 5 vertices.

[[images/RendererForTinInspection/Example1.png]]


## What the image tells us
The image created by RendererForTinInspection shows the elements in the Triangulated Irregular Network (TIN)
created by the IncrementalTin class.

**Vertices**   
* Vertices are labeled with their integer index value.
* The vertex index is an arbitrary value assigned to a vertex by the **application** code. 
* Vertex index values do not have to be unique, but making them unique can help with debugging and development.

**Edges**
* Edges are created and managed by the Tinfour Incremental TIN classes.
* Each edge has two sides.  One for each direction of traversal.
* Each side is numbered with a unique value (the "edge index").
* Each side of the edge is a unique object.  
* Each side has a forward and reverse link. Taken together, these links form a triangle.

**Triangles**
* Triangles are established by setting the link values for edges.
* A forward traversal of a triangle’s edges is always assigned in counterclockwise (anticlockwise) order.

In the picture, edge-index labels are placed on the **left** side of a edge. So for the edge connecting
vertex 0 to vertex 1, the index label "0" is placed to the left of the edge based on its direction
of traversal. When the edge is traversed in the opposite direction, from vertex 1 to 0, the label "1"
is placed on the left side of the edge.

In Tinfour, triangles are always traversed in counterclockwise order. So the triangle at the bottom
of the image is defined by vertices 0, 1, and 4, in that order. Internally to the code, the triangle is
represented by edges 0, 23, and 20, in that order.

# Using the RendererForInspection class to create an image
The following code snippet was used to create the image for the example above.

    // Construct a Triangulated Irregular Network (TIN),
    // Add vertices with arguments (x, y, z, index)
    IncrementalTin tin = new IncrementalTin(1.0);
    tin.add(new Vertex(0.0, 0.0, 10.0, 0));
    tin.add(new Vertex(1.0, 0.0, 15.0, 1));
    tin.add(new Vertex(1.0, 1.0, 20.0, 2));
    tin.add(new Vertex(0.0, 1.0, 15.0, 3));
    tin.add(new Vertex(0.5, 0.5, 13.0, 4));

    // Construct the renderer and set options for display
    RendererForTinInspection renderer = new RendererForTinInspection(tin);
    renderer.setEdgeLabelEnabled(true);
    renderer.setEdgeLabelDualSideConfiguration(true);
    renderer.setVertexLabelEnabledToShowIndex(true);

    // Make a 500-by-500 pixel image with 100 pixels of padding
    BufferedImage image = renderer.renderImage(500, 500, 100);
    ImageIO.write(image, "PNG", new File("Example1.png");

## The coordinate system for the image
The code for Example 1 creates a Delaunay triangulation with a coordinate domain in the range 0 to 1
along both the X and Y axes. To create the image, the RendererForTinInspection class constructs
a coordinate transformation that converts Cartesian coordinates to pixel coordinates.
In some cases, we might want to add our own mark up elements to an image.  To do so, an application
needs access to the coordinate transform and other metadata.  That metadata is available using
the alternate rendering method shown in the example below.

    // Make a 500-by-500 pixel image with 100 pixels of padding
    // but get an object that contains additional data related
    // to the rendering surface.
    RenderingSurfaceAid rsa = renderer.render(500, 500, 100);
    BufferedImage image = rsa.getBufferedImage();
    Graphics2D g2d = rsa.getGraphics2D();
    AffineTransform af = rsa.getCartesianToPixelTransform();

    // Use the affine transform to map a Cartesian coordinates
    // to pixel coordinates, and draw a small X
    // inside the triangle with vertices 0,4,3
    Point2D cartesian = new Point2D.Double(0.25, 0.5);
    Point2D pixel = new Point2D.Double();
    af.transform(cartesian, pixel);
    int iX = (int) pixel.getX();
    int iY = (int) pixel.getY();

    g2d.setColor(Color.red);
    g2d.setStroke(new BasicStroke(3.0f));
    g2d.drawLine(iX - 10, iY - 10, iX + 10, iY + 10);
    g2d.drawLine(iX + 10, iY - 10, iX - 10, iY + 10);

The results are shown in the image below:

[[images/RendererForTinInspection/Example2.png]]

Having access to the affine transform would also be useful if we were creating an interactive
application in which we wished to allow the user move his mouse over an image and see
the Cartesian coordinates for his mouse-pointer position.  The RenderingSurfaceAid class
provides access to the appropriate transform as shown in the code snippet below:

    AffineTransform pixelToCartesian = rsa.getPixelToCartesianTransform();




