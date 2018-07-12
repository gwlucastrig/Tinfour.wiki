**Under Construction -- Updates and Corrections Coming Soon**

# Introduction
The primary structure created by the [Tinfour software project](https://github.com/gwlucastrig/Tinfour) 
is the "Delaunay Triangulation".  Because it is advantageous to have a high-level understanding
of the Delaunay Triangulation when using the Tinfour software, this article
will provide a brief discussion of the subject.  The Delaunay Triangulation is an important
topic in graph theory and widely documented in published literature on the Web.
Readers desiring more detail will find that additional information is readily available. 

# An Optimal Triangulation
Given a set of arbitrarily distributed data points, there are many ways
to organize them in a triangular mesh. But not all possible triangle meshes provide
a favorable representation of the spatial relationships between points.
How do we decide which vertices to connect in such a way as to obtain an 
optimal structure? A Delaunay mesh-building process makes that decision 
based on a principle known as "the Delaunay criterion". The Delaunay 
criterion specifies a rule for using geometric considerations to determine 
whether a pair of neighboring triangles represents an optimal choice of connections.
When a pair fails to meet the criterion, the connections are reorganized so that
they are "Delaunay conformant". The process continues until all triangles in the mesh
meet the Delaunay criterion. In the end, the process creates a mesh that has
a number of attractive and useful features and is optimal in many regards.  

To illustrate this idea, the figure below shows an example of what happens 
when a set of points is connected in an arbitrary manner versus one that 
conforms to the Delaunay criterion. 

[[images/AboutTheDelaunay/DelaunayOptimality.png]]
 
To many people, the arrangement on the right appears more pleasing than the one on the left.
In addition to its aesthetic appeal, the Delaunay Triangulation has a number of favorable properties 
that were demonstrated by Boris Delaunay in 1934 and other researchers since. 

## Advantages of the Delaunay Triangulation
One important characteristic of the Delaunay is that it tends to make "good" choices about which
vertices are connected to each other.  In the example above, vertices in the triangulation on the left were connected
using a relatively unsophisticated technique that simply linked vertices together based on the order
in which they were added to the network. That's why some of the vertices that are located close together
end up being separated by an intervening edge. As you can see, the Delaunay did a much better job of connecting
vertices to their nearby neighbors. Another consequence of the Delaunay is that the 
triangles it produces are, on the whole, more nearly equilateral than those in other triangulations. 
For interpolation and data modeling purposes, these "robust" triangles have an advantage 
over "skinny" triangles in that they tend to provide a more uniform representation of the surface.
In particular, the robust triangles tend to result in more gradual changes in slope when computed 
across the edges than the skinny triangles.

## Understanding the Delaunay criterion
It is perfectly reasonable to use software tools based on the Delaunay Triangulation
without being overly concerned about the nature of the underlying Delaunay criterion.
But, for those who are interested, let's take a look at the principles at the 
foundation of the technique.

### The Circumcircle
From a proof in geometry, we know that three non-collinear points,
such as those that compose a triangle, define a unique circle. Thus each triangle in a TIN is associated
with a figure called the circumcircle. Two examples of triangles with corresponding 
circumcircles are shown in the figure below. 

[[images/AboutTheDelaunay/CircumcircleSizes.png]]

From the figure, a few characteristics of the circumcircle are immediately apparent:

  1. Skinny triangles produce larger circumcircles than robust triangles
     of a similar size.
  2. In skinny triangles the portion of the area of the circle not 
     covered by the triangle is proportionally larger than it is for robust triangles.
  3. The center of a circumcircle does not necessarily lie in the interior
     of the associated triangle.
  4. As its name implies, the circumcircle entirely encloses its associated triangle.

With those characteristics in mind, we will see that circumcircles play a key role in
the definition of the Delaunay criterion. Specifically, a triangulation is 
"Delaunay optimal" if and only if the following conditions are met:

  1.  All triangules formed by the mesh are non-degenerate. That is, no set of three collinear
      points is linked together into a single triangle. Such a triangle would have
      a zero area and a resulting circumcirle of infinite radius.
  2.  All triangles in the mesh produce a circumcircle which does not contain
      any other vertices from the mesh except for the three vertices that define the triangle.

The second item is the key to the Delaunay Triangulation. Consider the figure below
which shows triangle with vertices A, B, and C, with vertex D lying outside the
circumcircle of Triangle ABC. If we link together vertices to add triangle BCD,
the resulting network will be optimal from the perspective of the Delaunay criterion.
  
[[images/AboutTheDelaunay/VertexOutsideCircumcircle.png]]

If, however, we were to position vertex D so that it was inside the circumcircle
of Triangle ABC, the resulting triangulated network would not be Delaunay 
optimal. As the figure below illustrates, not only would vertex D be inside 
the circumcircle for ABC, but vertex A would be inside the circumcircle for
triangle BCD.

[[images/AboutTheDelaunay/VertexInsideCircumcircle.png]]

### Restoring Delaunay Optimality
So how can we correct the network to restore Delaunay Optimality?  In the figure above,
the edge BC seems to be the source of the problem.  What if we were to break the link 
between CB and instead connect edges A and D?  As the figure below shows, Delaunay
optimality is restored. Vertex C does not fall with the circumcircle of triangle 
ABD nor does vertex B fall with the circumcircle of Triangle ADC.

[[images/AboutTheDelaunay/VertexRelinked.png]]

The operation where a the common edge between two adjacent triangles triangles is
relinked is sometimes called a "flip".  The earliest Delaunay Triangulation 
algorithms were all based on using flip operations (see Lawson 1977).
Since then, more sophisticated approaches have been developed.

When a vertex is inserted into a TIN, there is nothing preventing it from
falling into more than one circumcircle.  In such cases, more than
one edge may require flipping.  An example of a case where a single
insertion requires multiple edge modifications is provided below.
The image on the left shows the original TIN before the insertion point
was added to the structure. The image on the right shows the resulting
network with both additional and modified edges. The light green line segments in the 
image show where edges from the original structure were flipped
to create the new structure.

[[images/AboutTheDelaunay/TinModified.png]]

# Conclusion
The Delaunay Triangulation provides the foundation for the Tinfour software library
and many, many other software packages that perform surface analysis applications.
In this paper we briefly considered some of the underlying ideas of the
Delaunay Triangulation and gave a high-level view of how it is specified.
A complete discussion of the uses and extensions of the Delaunay Triangulation
is beyond the scope of this wiki. If you are interested in learning more,
I encourage you to search the web for more information about this
truly remarkable structure.

# References
Delaunay, Boris (1934). "Sur la sphère vide", 
_Otdelenie Matematicheskikh i Estestvennykh Nauk 7_, p. 793–800

Lawson, C.L. (1977). “Software for C<sup>1</sup> surface interpolation”, 
_Mathematical Software III_, Rice, J.R. ed., pages 161-194, Academic Press, NY.
 