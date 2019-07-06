**Under Construction:  Corrections and Additions Coming Soon**

#  Introduction

Part I of this series introduced the Simple Volumetric Model (SVM), an application that
could compute the capacity, volume, and surface area for a lake or reservoir
accounting for variations in water level (see [Lucas, 2019](https://github.com/gwlucastrig/Tinfour/wiki/Using-the-Delaunay-to-Create-a-Reservoir-Volume-Model)). The earlier article focused on 
the general principles and algorithms used in the model. This article will offer
guidance on how to configure and use the application for your own data analysis
purposes.

The Simple Volumetric Model (SVM) was written as a demonstration application
for the Tinfour Software library.  At present, it is implemented as a text-only
application that does not provide a Graphical User Interface (GUI).
If there is sufficient interest from potential users, the Tinfour project will
develop a truly interactive application with a mature GUI in the future.

Until then, operating the SVM does require some knowledge of computer
concepts and using a command-window interface.   Information about setting up Tinfour
and launching a command-window is given in our companion wiki articles
[Tinfour Execution from the Command Line](https://github.com/gwlucastrig/Tinfour/wiki/Tinfour-Execution-from-the-Command-Line)
and [Tinfour Execution Shortcut for Windows](https://github.com/gwlucastrig/Tinfour/wiki/Tinfour-Execution-Shortcut-for-Windows).

##  Getting Started
Once Tinfour is set up, you should be able to launch the Simple Volumetric Model using the 
"fat jar" file TinfourSvm-2.1-jar-with-dependencies.jar (making appropriate adjustements
for the Tinfour release you are using).  This Jar file is bundled with all the dependencies
and resources required for SVM.  You may launch it from the command window by changing
the directory to the folder where the Jar file is located and typing the following command:

```
java -jar TinfourSvm-2.1-jar-with-dependencies.jar -help
```
If your installation is setup correctly, this command will result in the application printing
a short set of help information to the command window:

```
Usage information for Simple Volumetric Model (SVM)

  -properties  <file Specifies the path for the input properties file
  -template           Prints an example properties file to the console
  -inspect     <file or directory
                      Inspects and reports on the content
                      of the specified Shapefile and its associated
                      DBF file.  If a directory is specified, reports
                      the content of every Shapefile in the directory
```
						  
## The SVM Properties File
SVM uses the specifications in a properties file to determine where to obtain
input bathymetry data and options for performing its analysis. The -properties
option should be followed by a file-specification providing a valid path for the
input properties file. For example, if the specifications for analysis were given
in a file named _SVM_example.properties_, the command to process the problem it specifies would be:

```
java -jar TinfourSvm-2.1-jar-with-dependencies.jar -properties SVM_example.properties
```

The properties file is a simple text file formatted in a syntax based on the conventions
used in many Java applications.  To see what one looks like, you could type the following
command

```
java -jar TinfourSvm-2.1-jar-with-dependencies.jar -template
```

This command prints the text of an example SVM properties file to the command window.  If you
wish, you can redirect the output to a file and then edit that file for your particular
input data and desired results. The template file includes quite a bit of documentation describing
the properties that SVM supports. It also provides, as an example, the settings that were used for the
Alan Henry Reservoir analysis described in the previous article. 

Finally, the -inspect option provides a way of printing the metadata for files giving
data in the industry-standard Shapefile format.  I used this option when I was first
trying to understand the content of the Alan Henry Reservoir Shapefiles that I used for
the previous article. You may find this option useful if you do not have access to a
GIS tool such as ArcGIS or QGIS. As an argument, it accepts either an individual Shapefile
or a path to a folder containing multiple Shapefiles.  For example, if you had a
folder containing the Alan Henry Shapefiles (Texas Water Development Board, 2018),
you could obtain metadata using the command: 

```
java -jar TinfourSvm-2.1-jar-with-dependencies.jar -inspect AlanHenry > AlanHenryMetadata.txt
```

The command writes the metadata for all Shapefiles in a folder named AlanHenry.
For the example above, I redirected the output to a text file called AlanHenryMetadata.txt. 
Here's the results for the main bathymetry sample points data file.  Based on the magnitude
and range of the data values, we can deduce that the Shapefile stored the elevations for the reservoir bottom
in feet above mean sea level (feet MSL) in the attribute named "current_su".
When I was exploring the data, I ruled out the "pre_impoun" attribute because it appeared
to refer to the "pre-impoundment" elevations of the surface before the construction of the dam
that created the reservoir.  Since it was likely that the bottom had changed over the years
since then (due to sedimentation and other factors), I elected to use the "current" data.
```
Shapefile Name:   AH17_surveypts.shp
Shapefiile Type:  PointZ    (Z coordinate supplied)
Bounds
   X Min,Max:  1151977.209487,  1193731.027240
   Y Min,Max:  7060277.335738,  7079637.831040
   Z Min,Max:             NaN,             NaN

Survey results 
  N Records:         189705
  N Parts:           189705
  N Points:          189705
  Z Min:              2144.910000
  Z Max:              2215.100000
  Z Avg:              2187.663776

Analysis of DBF file 
N Records:    189705
N Fields:         12

                      width             min                   max           unique values
  0. x            F   19.11       1151977.209490        1193731.027240        189697
  1. y            F   19.11       7060277.335740        7079637.831040        189697
  2. latitude     F   19.11            33.009788             33.064327        185171
  3. longitude    F   19.11          -101.164618           -101.028759        187340
  4. z            F   19.11             1.450000             71.580000          4563
  5. lake_eleva   F   19.11          2212.210000           2216.560000            15
  6. current_su   F   19.11          2144.910000           2215.100000          6166
  7. pre_impoun   F   19.11          2134.050000           2214.840000          7200
  8. sediment_t   F   19.11             0.000000             17.570000          1448
  9. sdi_filena   C  254    sdi:17062001          sdi:18051607                   807
 10. date         D    8    2017-06-20            2018-05-16                       7
 11. time         C  254    12:52:03.960000       18:55:01.670000             182738	
```
		  
#  References
 
Lucas, G. (2019). Using the Delauany to Create a Reservoir Volume Model. Retrieved May, 2019 from https://github.com/gwlucastrig/Tinfour/wiki/Using-the-Delaunay-to-Compute-a-Reservoir-Volume-Model.
 
Texas Water Development Board &ndash; Hydrographic Survey Program [TWDB]. (2018). Volumetric and Sedimentation Survey of Alan Henry Reservoir, August 2017 Survey. Austin, TX. Retrieved May, 2019 from http://www.twdb.texas.gov/hydro_survey/alanhenry/2017-08/AlanHenry2017_FinalReport.pdf
 
