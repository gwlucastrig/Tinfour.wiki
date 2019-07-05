**Under Construction:  Corrections and Additions Coming Soon**

#  Introduction

Part I of this series introduced the Simple Volumetric Model (SVM), an application that
could compute the capacity, volume, and surface area for a lake or reservoir
accounting for variations in water level.   The earlier article focused on 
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

>   java -jar TinfourSvm-2.1-jar-with-dependencies.jar -help

If your installation is setup correctly, this command will result in the application printing
a short set of help information to the command window:

>	Usage information for Simple Volumetric Model (SVM)
>
>	  -properties  <file> Specifies the path for the input properties file
>	  -template           Prints an example properties file to the console
>	  -inspect     <file or directory>   
>                         Inspects and reports on the content
>						  of the specified Shapefile and its associated
>						  DBF file.  If a directory is specified, reports
>						  on the content of every Shapefile in the directory
						  
## The SVM Properties File
SVM uses the specifications in a properties file to determine where to obtain
input bathymetry data and options for performing its analysis. The -properties
option should be followed by a file-specification providing a valid path for the
input proeprties file. For example, if the specifications for analysis were given in a file named

>    SVM_example.properties

the command to process the problem it specifies would be

>   java -jar TinfourSvm-2.1-jar-with-dependencies.jar -properties SVM_example.properties

The properties file is a simple text file given in a syntax based on the conventions
used in many Java applications.  To see what one looks like, you could type the following
command

>   java -jar TinfourSvm-2.1-jar-with-dependencies.jar -template



						  
#  References
GIS Geography (2018). Inverse Distance Weighting (IDW) Interpolation. Accessed May, 2019 from https://gisgeography.com/inverse-distance-weighting-idw-interpolation
 
Lucas, G. (2018). Using the Delauany to Compute Lake Volume – Part 1. Retrieved May, 2019 from https://github.com/gwlucastrig/Tinfour/wiki/Using-the-Delaunay-to-Compute-Lake-Volume-Part-1

McEwen, T., Pothina, D., & Negusse, S. (2011). Improving efficiency and repeatability of lake volume estimates using Python. Proceedings of the 10th Python in Science Conference. (SCIPY 2011). Retrieved May, 2019 from http://conference.scipy.org/proceedings/scipy2011/pdfs/tyler_mcewen.pdf

Merwade, V., & Maidment, D. (2004), Geospatial Description of River Cannels in Three Dimensions (CRWR Online Report -04-08) University of Texas at Austin,  Center for Research in Water Resources. Retrieved May, 2019 from https://repositories.lib.utexas.edu/handle/2152/6995.
 
Texas Water Development Board. (2018). Volumetric and Sedimentation Survey of Alan Henry Reservoir, August 2017 Survey. Austin, TX. Retrieved May, 2019 from http://www.twdb.texas.gov/hydro_survey/alanhenry/2017-08/AlanHenry2017_FinalReport.pdf

Texas Water Development Board. (2019). Completed Surveys & Data. Retrieved May, 2019 from http://www.twdb.texas.gov/surfacewater/surveys/completed/list/index.asp
 
