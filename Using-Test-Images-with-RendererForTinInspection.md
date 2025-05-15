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
* Each edge has two sides.  Each side is numbered with a unique value.
* Each side of the edge is a unique object.  
* Each side has a forward and reverse link. Taken together, these links form a triangle.t.

**Triangles**
* Triangles are established by setting the link values for edges.
* A forward traversal of a triangle’s edges is always assigned in counterclockwise (anticlockwise) order.




