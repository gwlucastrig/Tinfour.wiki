**Under construction -- More content coming soon**

# Introduction
The RendererForTinInspection utility assists software development by producing diagnostic images from Tinfour's Triangulated Irregular Network (TIN) classes (in Tinfour, all TINs are proper Delaunay triangulations).  The utility is configured to illustrate the structural elements of the TIN and provide visual insights into the way the software works.  The RendererForTinInspection utility is included in Tinfour’s _core_ module and can be integrated into test and example applications with minimal effort.

The assist in understanding the use of the renderer class and the images it produces, you may find it helpful to see our documentation for the concepts and data structures used in Tinfour. These concepts are described in detail in our document [Data Elements and Algorithms for the Tinfour Libary](http://gwlucastrig.github.io/Tinfour/doc/TinfourAlgorithmsAndDataElements.pdf "Data Elements and Algorithms").  You may also find it useful to see some of the other articles in this wiki, particularly the [Tutorial Using Edge-Based Techniques](https://github.com/gwlucastrig/Tinfour/wiki/Tutorial-Using-Edge-Based-Techniques-Part-1  "Tutorial Using Edge-Based Techniques").

## What the renderer does

The figure below shows an example image created from a simple TIN that was built from 5 vertices.

[[images/RendererForTinInspection/RendererForTinInspectionExample1.png]]


## Concepts
The image created by RendererForTinInspection embeds the following concepts

**Vertices**   
* Defined by the application and supplied to Tinfour's _Incremental TIN_ classes (IncrementalTIn and SemiVirtualIncrementalTin).
* Assigned an arbitrary integer index value by the application. Vertex index values do not have to be unique.  Unique indices are often useful for debugging and development purposes.
* The figure shows vertices in black and labels them with their application-supplied index values

**Edges**
* Created by the Tinfour Incremental TIN classes.
* Assigned integer index values by Tinfour
* Consist of two components, one for each potential direction of traversal.
* Paired components are referred to as the “dual” of each other.
* For internal bookkeeping and memory management, Tinfour refers to the even-numbered component as the “baseline edge”. But the baseline edge is not more significant than its dual.
* Each edge component has a forward and reverse link. Taken together, these links form a triangle.
* The figure shows vertices in light gray and labels them at their midpoints with their Tinfour-supplied index values.
The edge labels always appear to the left of the edge direction of traversal. The edge component from vertex 0 to vertex 4 has an index of 3. The label lies to the left of the edge. The dual component, from vertex 4 to vertex 0, is labeled with the numeral 2 to the left side of that component.

**Triangles**
* Triangles are established by setting the link values for edges.
* A forward traversal of a triangle’s edges is always assigned in counterclockwise (anticlockwise) order.




