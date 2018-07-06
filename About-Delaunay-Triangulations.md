The primary structure created by the [Tinfour software project](https://github.com/gwlucastrig/Tinfour) is the "Delaunay Triangulation".  Because having at least a high-level understanding of the Delaunay Triangulation is advantageous when using the Tinfour software, this article will provide a brief discussion of the topic.  The Delaunay triangulation is an important topic in graph theory and widely documented on the Internet. Readers desiring more details will find that additional information is readily available. 

Given a reasonably large set of unstructured data points, there are many ways to organize them in a triangular mesh. But not all possible triangle meshes provide a favorable representation of the spatial relationships between points. How do we decide which vertices to connect in such a way as to obtain an optimal structure? A Delaunay mesh-building process makes that decision based on a principle known as "the Delaunay criterion". The Delaunay criterion specifies a rule for using geometric considerations to determine whether a pair of neighboring triangles represents an optimal choice of connections. When a pair fails to meet the criterion, the connections are reorganized so that they are "Delaunay compliant". The process continues until all triangles in the mesh meet the Delaunay criteria. In the end, the process creates a  a mesh that has a number of attractive and useful features and is optimal in many regards.  To illustrate this idea, the figure below shows an example of what happens when a set of points is connected in an arbitrary manner versus one that conform to the Delaunay criterion. 

[[images/AboutTheDelaunay/DelaunayOptimality.png]]
 
To many people, the arrangement on the right seems more pleasing to the eye than the one on the left. In addition to its aesthetic appeal, the Delaunay Triangulation has a number of favorable properties that were demonstrated by Boris Delaunay in 1934 and other researchers since. 

One important characteristic of the Delaunay is that it tends to make "good" choices about which
vertices are connected to each other.  In the example above, vertices in the triangulation on the left were connected
using a relatively unsophisticated technique that simply linked vertices together based on the order
in which they were added to the network. That's why some of the vertices that are located close together
end up being separated by an intervening edge. As you can see, the Delaunay did a much better job of connecting
vertices to their nearest neighbors. Another consequence of the Delaunay is that the 
triangles it produces are, on the whole,  more nearly equilateral than those in other triangulations. For interpolation and data modeling purposes, these "robust" triangles have an advantage 
over "skinny" triangles in that they tend to provide a more uniform representation of the surface.
In particular, the robust triangles tend to result in more gradual changes in slope when computed 
across the edges than the skinny triangles.

The many uses of both the Delaunay Triangulation are beyond the scope of this wiki. If you are interested in learning more, I encourage you to search the web for more information about this truly remarkable
structures.