# Project Roadmap #
Currently, Tinfour is a one-man project.  The long-term plan is to accept
contributions from other developers. Migration to a  multi-contributor approach
will be dependent on code maturity and public interest
(i.e. whether anyone actually wants to work on it).

## Current Work ##

### The Constrained Delaunay Triangulation (CDT)###
Currently, I have completed step four of a five-step implementation of the
Constrained Delaunay Triangulation. Expected completion by the end of January 2016.

The implementation steps:

1. (Done) Add constraint capability to the standard TIN package. 
2. (Done) Make natural neighbor and geographically-weighted interpolators
    recognize constraint edges.
3. (Done) Add constraint capability to the semi-virtual TIN package.
4. (Done) Implement the ability to restore Delaunay conformity to the mesh
          after constraints are inserted (sometimes called the "Conforming Delaunay Triangulation")
5. (Done 5 Feb 2017) Integrate the new CDT capability into the Tinfour Viewer demo, perhaps adding
   a limited ability to read constraints from Shapefiles.

Beyond the initial implementation of constraints, I am investigating
a way of maintaining Delaunay conformance after constraints are inserted.
When constraint edges are inserted into a Delaunay triangulation, the 
constraint edges take precedence over the in-circle criterion
which is the thing that makes the Delaunay triangulation so attractive.
The resulting TIN may no longer be Delaunay optimal.  We can
restore that optimality by adding new points along the constraint edges.
The Z values for these points are generally interpolated from the original
values supplied as part of the constraint geometry. The two-fold challenge to
the algorithm is to avoid excessive processing times and to 
not create more points than are necessary to support the Delaunay criterion 

Note that points will only be inserted on the constraint edges.
This approach should not be confused with other, well-known techniques
for [Delaunay refinement](https://people.eecs.berkeley.edu/~jrs/papers/2dj.pdf)
by adding artificial points (Steiner points) to improve the
geometry of triangles in the TIN. The implementation of refinement techniques 
may be considered in the future
   
## Future Work ##
Future work will, of course, depend on whether the Tinfour project
develops a user community. The items below describes some ideas we
are considering for future development. Your feedback is welcome.

### Adding and removing vertices to and from a constrained triangulation ###
The current implementation does not allow an application to modify the
TIN after constraints are added.  The motivation for this design choice
was mainly performance.  If an Iincremental TIN is permitted to add vertices after 
constraints are added, then each edge in the neighborhood of the insertion
vertex must be tested to see if it is constrained. Doing so adds some overhead
to the process.  However, a careful implementation should be able to keep
that overhead to a minimum.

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
