# Project Roadmap #
Currently, Tinfour is a one-man project.  The long-term plan is to accept
contributions from other developers. Migration to a  multi-contributor approach
will be dependent on code maturity and public interest
(i.e. whether anyone actually wants to work on it).

## Current Work ##

### The Constrained Delaunay Triangulation (CDT)###
As of 5 February 2017, implementation of the Constrained Delaunay Triangulation (CDT) including
support for restoring Delaunay conformity after constraints are added is complete.
A CDT capability is now available in both the standard library and in the Tinfour Viewer application.

A few minor improvements will follow in the following weeks

1. Improvements to CDT rendering in the Tinfour Viewer, with point-reduction logic added
   when zooming out over a large area of data.
2. Small performance improvements and implementation clean up.
3. Additional documentation.


   
## Future Work ##
Future work will, of course, depend on whether the Tinfour project
develops a user community. The items below describes some ideas we
are considering for future development. Your feedback is welcome.
And, naturally, if you are interested in undertaking any software
development related to the Tinfour project, your participation
is welcome.

### Add support for LAZ files in the Tinfour Viewer ###
The Tinfour Viewer does not currently allow the user to read data from a compressed Lidar LAZ file.
A new Java API for reading compressed Lidar files is now available through a recent project on github.
This API will be integrated into the Viewer in the near future.


### Adding and removing vertices to and from a constrained triangulation ###
The current implementation does not allow an application to modify the
TIN after constraints are added.  The motivation for this design choice
was mainly performance.  If an incremental TIN is permitted to add vertices after 
constraints are added, then each edge in the neighborhood of the insertion
vertex must be tested to see if it is constrained. So the overhead required 
to permit vertices to be added and removed after constraints are inserted would slow down the
construction of the TIN in the phase of operations before constraints are added. 
But because that function is useful, our hope is that a careful implementation
should be able to keep that overhead to a minimum.

The ability to add and remove vertices to a constrained triangulation will
permit the implementation of cross-validation tests to evaluate how 
constraints affect the accuracy of surface modeling.  It should also permit the
implementation of Delaunay Refinement for Constrained Delaunay Triangulations.

### Delaunay refinement ###
Delaunay triangulations attempt to produce a robust set of triangles, but
can sometimes give rise to "skinny" triangles, especially near mesh boundaries
and constrained edges.  Delaunay refinement techniques attempt to improve the
quality of the mesh by inserting artificial vertices (Steiner points) into
the TIN. A good discussion of the issues is given by Jonathan Shewchuk's notes on
[Delaunay refinement](https://people.eecs.berkeley.edu/~jrs/papers/2dj.pdf).

There's no reason why Delaunay Refinement could not be implemented by an independent
developer.  In support of that, some of the internal elements in the incremental TIN
classes will have to exposed via a public API.  The Tinfour development team is 
prepared to work with any interested party in doing so.

### Unifying the standard and semi-virtual incremental TIN classes ###
In the current implementation, the standard and semi-virtual incremental TIN classes
feature a substantial amount of redundant code.  This unfortunate state of affairs arose during implementation because of performance issues and the incompatibility of the QuadEdge and SemiVirtualEdge classes used by the respective packages.  When I attempted to write code that would use a generic interface for edges,  it suffered from substantial performance issues due to the cost of "downcasting" Java references when linking edges together in the TIN. I am currently investigating ways to avoid this overhead and consolidate as much as possible for the two packages.  

### Other ideas ###
If you are interested in seeing new capabilities added to Tinfour,
I have a couple of ideas and would like to hear about yours.

I'd like to see an extension of Tinfour to build Voronoi Diagrams 
and perhaps conduct rendering and analysis using that graphical structure
which is closely related to the Delaunay Triangulation.

I'd also like to have the Tinfour Viewer application
extend the support for metadata obtained from LAS files, particularly
those elements using Well-Known Text (WKT) format and GeoTIFF tags.

