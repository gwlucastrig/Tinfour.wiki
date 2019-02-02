**Under Construction -- Please return to this page when it is complete**

# Introduction
One of the goals of the Tinfour software project is to keep its structure and
organization as simple as possible. Its design strives to avoids complicated
software build processes and external dependencies. By doing so, we hope to ensure
that both the source code and compiled API will remain accessible to developers
and researchers who wish to use it in their own implementations. 

The overall code base is organized into four separate modules: core, gis, analysis, and demo.
Although Tinfour may seem a rather small software project to be divided into so many
separate modules, this approach has an advantage. It allows developers to select
only the modules that they need for their own applications. Each module includes a
distinct set of functions that are separated by general purpose and external dependencies.
And each module is associated with its own compiled Jar file.  If you wish, you can obtain these Jar files
directly from the [Maven Central Repository](https://search.maven.org/search?q=Tinfour) website, or you can build them yourself.

A description of the Tinfour modules, and their dependencies, is given in the table below:
 
<table>
<tr>
<th width="10%">Module</th>
<th width="65%">Description</th>
<th width="25%">Dependencies</th>
</tr>

<tr>
<td>core</td>
<td>Core classes and interfaces for Tinfour project.
</td>
<td>None</td>
</tr>

<tr>
<td>gis</td>
<td>
Utilities for reading data from Geographic Information System
products including Shapefiles and Lidar.
</td>
<td>
TinfourCore<br>
laszip4j*
</td>
</tr>


<tr>
<td>analysis</td>
<td>
Utilities for performing geospatial and statistical analysis
over Tinfour structures (such as the Delaunay Triangulation).
</td>
<td>
TinfourCore<br>
Apache Commons Math 3*
</td>
</tr>

<tr>
<td>demo</td>
<td>
Demostration utilities including the TinfourViewer user application,
performance tests, and example code.
</td>
<td>
TinfourCore<br>
TinfourGis<br>
TinfourAnalysis<br>
laszip4j*<br>
Apache Commons Math 3*<br>
</td>
</tr>
<tr>
<td colspan=3>*Apache Commons Math 3 and laszip4j are external projects.<br>
Compiled Jar files may be obtained via the Maven Central Repository.
</td>
</tr>

</table>

# Tinfour and the Maven Build Process
Starting with Release 2.0, Tinfour uses the Maven build process. Maven has many
useful features, but if you don't have Maven installed on your own system
(or if you simply _prefer_ not to use Maven), you can still build the Tinfour
code without it. Some hints on doing so are given below. 

One of the nice things that Maven _does_ do is to automatically download the
Jar files or other external resources that are specified in its build configuration.
Again, if you don't use Maven, it's easy enough to download these elements by hand.
But, for those of you who do use Maven, you may automatically download the Tinfour Jar files
by including the following lines in your own pom.xml files. Please feel
free to remove any dependencies that you do not need by following the guidelines
in the table above. And please check for the latest versions, since the Tinfour code
may change more quickly than this wiki page is updated.

	<dependencies>
		<dependency>
			<groupId>org.tinfour</groupId>
			<artifactId>TinfourCore</artifactId>
			<version>2.0</version>
		</dependency>                
		<dependency>
			<groupId>org.tinfour</groupId>
			<artifactId>TinfourGis</artifactId>
			<version>2.0</version>
		</dependency>			  
		<dependency>
			<groupId>org.tinfour</groupId>
			<artifactId>TinfourAnalysis</artifactId>
			<version>2.0</version>
		</dependency>
		<dependency>
			<groupId>org.tinfour</groupId>
			<artifactId>TinfourDemo</artifactId>
			<version>2.0</version>
		</dependency>

		<!-- laszip4j is required by TinfourGIS -------------------->
		<dependency>
			<groupId>com.github.mreutegg</groupId>
			<artifactId>laszip4j</artifactId>
			<version>0.5</version>
		</dependency>
		<!-- Apache Commons Math 3 is required by TinfourAnalysis -->
		<dependency>
			<groupId>org.apache.commons</groupId>
			<artifactId>commons-math3</artifactId>
			<version>3.6.1</version>
		</dependency>
	</dependencies>

# Hints on Building Tinfour without Maven

**Under construction.  More text coming soon.**

 