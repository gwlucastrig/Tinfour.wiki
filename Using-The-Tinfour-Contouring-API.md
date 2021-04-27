**Under Construction:  Additional content coming soon**

# Introduction
The Tinfour contouring package provides the ability to create contour elements from Delaunay triangulations.
It produces contours directly from the triangulated mesh structure. Intermediate forms such as grids (rasters)
are not required. Because the Tinfour implementation operates directly over the source data, it avoids the overhead
and possible loss of accuracy that result from algorithms that involve interpolating unstructured data
into a grid before contouring.

<img align="right" width="500" height="638" src="images/TinfourContouring/SvmArbuckleContour.png">
Referring to the figure to the right, note that a contouring operation can produce both contour lines and
polygons constructed from those lines.  The Tinfour implementation refers to these polygons as contour regions.
Both contours and regions are produced by the constructor for the ContourBuilderForTin class.
Region production is optional.

The steps for creating a set of contour objects are as follows:
1. Identify a set of sample points giving measurements of a surface taken at arbitrary positions. Such collections of sample points are often referred to as "unstructured data" or "scattered data sets".
2. Create a Tinfour incremental TIN (Delaunay triangulation) instance. Populate the TIN using the sample points from step 1 as vertices.
3. Use the TIN as an input into Tinfour's ContourBuilderForTin class (the "builder").  Specify values for the desired contours (e.g. the "z values" for the contours). All contour-producing operations are performed by the ContourBuilderForTin class' constructor.
4. Extract the resulting contours and contour regions from the builder and use them for rendering or analysis operations.