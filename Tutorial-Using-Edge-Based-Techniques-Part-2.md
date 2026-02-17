****Under Construction****: More content coming soon.
 
# Introduction

In Part I of this series of wiki articles, we described how to use Tinfour's pinwheel iterator
to identify the immediate neighbors of a vertex in a Delaunay triangulation.
In this second part of the _Tutorial Using Edge-Based Techniques_ we will look at how we can
use that concept to implement an application that detects anomalous sample points
within a data survey. 

The demonstration application we present here is based on the algorithms and ideas
described in the _Tinfour Project Notes_ webpage 
[Using the Delaunay triangulation to detect anomalies in unstructured data](https://gwlucastrig.github.io/TinfourDocs/DelaunayAnomalyDetection/index.html).
That article offered a real-world example that detected problematic temperature reports in a set of
weather observations collected for a single hour in March of 2019. At that time, there was a significant
error in data reported by a weather station located in the Gulf of Mexico. In general, Tinfour's _Project Notes_
center on concepts that could be applied using any software library that supported the Delaunay triangulation
while these wiki pages focus on concrete implementations using the Tinfour API.
So in these notes, we will look at the specific code techniques we used to obtain
the results in the _Project Notes_.

