**Under Construction:  Content coming soon**

# Introduction
The Tinfour contouring package provides the ability to create contour elements from Delaunay triangulations.
It produces contours directly from the triangulated mesh structure. Intermediate forms such as grids (rasters)
are not required. Because the Tinfour implementation operates directly over the source data, it avoids the overhead
and possible loss of accuracy that result from algorithms that involve interpolating unstructured data
into a grid before contouring.

<img align="right" width="500" height="638" src="images/TinfourContouring/SvmArbuckleContour.png">
Referring to the figure to the right, note that a contouring operation can produce both _contour lines_ and
polygons constructed from those lines.  The Tinfour implementation refers to these polygons as _contour regions_ .
Both contours and regions are produced by the constructor for the ContourBuilderForTin class.
Region production is optional.