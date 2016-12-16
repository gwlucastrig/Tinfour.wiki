When I began developing the Constrained Delaunay Triangulation (CDT), I didn't realize
that there would be any need to explain what it was. I thought that the subject would
be so well covered on the web that there would be nothing I could possibly
add to the conversation. But it turned out that while some of the material on the web was quite good,
much of it was too technical for readers who weren't already familiar with the
applications of the CDT. So, to supplement that information, this wiki entry provides a high-level introduction to
the ideas and uses of the Constrained Delaunay Triangulation. 

The Delaunay criterion defines a rule that allows systems like Tinfour
to organize unstructured sample points (vertices) into a 
triangular mesh that is optimal in many regards.  Part of the process
of building that mesh involves selecting which vertices are connected
to which of their neighbors. In the ordinary Delaunay triangulation, the process 
is free to determine which vertices connect to which based on the Delaunay criterion.
That optimality makes the Delaunay useful for modeling 
surfaces and performing data interpolation.
But there are applications that require limits, or constraints, on how vertices
are connected.     

Now let's consider an example where connecting vertices to
their immediate neighbors is not necessarily the best treatment of
a data set. The Delaunay provides an excellent tool for treating 
terrestrial surface elevations derived from scattered points
such as survey positions, GPS data, or Lidar information.
But it is only effective when the elevation data can be modeled as
a continuous surface (or, at least, approximated by a continuous surface).
Consider what happens when our survey area
includes a cliff, or even the edge of a building. The elevation changes
instantaneously, and interpolating values across the boundary 
(be it a cliff, building, or even a road) yields questionable values.

The Constrained Delaunay Triangulation allows us to insert a
collection of edges into the triangular mesh that supersede
the Delaunay criterion and constrain the way vertices are
connected in the mesh.

The figure below illustrates the concept.  The data shown occurs in two
separate regions. The ordinary Delaunay creates connections between the
the separate vertices at will. The constrained Delaunay adds more 
information to the system in the form of edges that define the limits
of the data regions. In the figure, the constraint is shown as the
vertical edge at the center of the triangulation.

![Adding constraints to the Delaunay](https://github.com/gwlucastrig/Tinfour/blob/master/doc/images/wiki/WhatIsTheCDT/CDT_Example_0.png "Adding constraints to the Delaunay")

One of the drawbacks of adding constraints to the triangulation is that not
all the triangles in the mesh will necessarily conform to the Delaunay criterion. In particular,
the constraint may give rise to "skinny" triangles such as those that appear near the
constrained edge in the figure. Such artifacts are often undesirable when using
the triangulation to interpolate values or model a surface. Also, many applications
take advantage of the fact that the Delaunay Triangulation is easily mapped
to another important graphical structure, the Voronoi Diagram. If the addition of constraints
renders the triangulation non-Delaunay, it no longer has an associated Voronoi Diagram.

One way to restore Delaunay optimality was described by Rognant, et al. (see below), who also
offered a brief mathematical proof of the technique. The technique adds synthetic points 
along the constraint edges as illustrated in the figure below. The constraint edges are
subdivided into smaller edges and the resulting triangles all conform to the Delaunay criterion.
Optimality is restored.
 
![A conforming triangulation](https://github.com/gwlucastrig/Tinfour/blob/master/doc/images/wiki/WhatIsTheCDT/CDT_Example_3.png "A conforming triangulation")

In the figure above, the insertion points were derived by keeping track of where the constraint edge intersected
existing edges in the original, fully Delaunay, triangulation. This method is being added to the Tinfour
implementation in the next phase of the CDT implementation. It has not yet been decided if Delaunay
restoration will be an optional operation or mandatory. Rognant described a number of other methods for
creating synthetic points, but this is the one that the Tinfour project has elected to use.

### Examples ###
The image below shows triangulations based on the outline of the letters C, D, and T.  It was created using the LogoCDT application which is included with the example code in the Tinfour distribution. The first triangulation is an ordinary Delaunay Triangulation. Because the back of the letter D is not a Delaunay compliant edge, 
it was omitted from the mesh by the vertex-connection logic. In the second triangulation, 
the outlines were added as a series of constrained edges, so the missing edge
was restored.  The outer bounds of a Delaunay Triangulation is always a convex polygon, so the first two triangulations include edges that are exterior to the letters. The LogoCDT application specified the letter shapes using Tinfour's PolygonContraint class. The polygon-based constraint provides a way of dividing the overall TIN extent into separate sub regions (the data and non-data areas).  The rendering logic in LogoCDT used this information to decide which edges to suppress when it drew the image.  

![Using constraints to preserve letter forms](https://github.com/gwlucastrig/Tinfour/blob/master/doc/images/wiki/WhatIsTheCDT/LogoCDT.png "Using constraints to preserve letter forms")

Let's conclude this wiki page with a practical example. Geographic
Information Systems (GIS) use constraints to support a feature
called "breaklines".  Breaklines are line-based representations
of geophysical features such as cliffs, roads, rivers, or shorelines
that represent discontinuities in the surface. These linear features
need to be preserved in the triangulation to provide a correct
treatment of the data.  Let's consider the case of a shoreline.
 
The company I work for has a pretty neat weather and mapping application
called [wXstation](http://www.sonalysts.com/products/wxstation/ "wXstation").
I did a quick hack to integrate the Tinfour libraries
into the application to demonstrate bathymetry (water depth) modeling.
The numbers shown in the nautical image to the left below indicate _soundings_
collected at scattered points over the harbor. The soundings
give water depth in feet. If the they are connected in an
ordinary Delaunay Triangulation, the edges cross land and the
interpolated surface would indicate that at least some
of the terrestrial areas are underwater as shown in the picture
to the right.  

![Soundings and ordinary Delaunay](https://github.com/gwlucastrig/Tinfour/blob/master/doc/images/wiki/WhatIsTheCDT/PearlSoundings01b.jpg "Soundings and ordinary Delaunay")

We can correct this misrepresentation by adding
the shoreline as a set of constraint edges. The result is shown below

![Soundings with shoreline constraints](https://github.com/gwlucastrig/Tinfour/blob/master/doc/images/wiki/WhatIsTheCDT/PearlSoundings02b.jpg "Soundings with shoreline constraints")

### References ###
Rognant, et al (1999). The Delaunay constrained triangulation: The Delaunay stable algorithms.
 "IEEE International Conference on Information Visualization 1999", pg. 147-152.

 
 
