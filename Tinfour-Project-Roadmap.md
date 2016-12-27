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
5. Integrate the new CDT capability into the Tinfour Viewer demo, perhaps adding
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
develops a user community. A number of future development concepts
are being considered. Feedback is welcome.

 

