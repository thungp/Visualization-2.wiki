Prerequisite:
Netbeans IDE 8.2
JDK 1.8
Processing 3.3.2

In Processing:
File - Export Application - Platforms (Windows) -Export
(it creates two folders under the Processing folder:
application.windows32
application.windows64
)
FYSA:
Process will also clobber (by overwriting the java files in the application.windows32/64 directory (beware if you start making changes to java files in that directory from netbeans). 
Processing 3.x also packages the relevant jar files in a folder called lib.  However, it may be more convenient w/i netbeans
to define a central location for processing core jar files.
Also appears that netbeans is git aware and 
added the following to the top level .gitignore
/Processing/orb_plot_progression/spherePlot007_oop_java/application.windows64/JavaApplication2/nbproject/private/
/Processing/orb_plot_progression/spherePlot007_oop_java/application.windows64/JavaApplication2/build/
/Processing/orb_plot_progression/spherePlot006_oop_java/application.windows64/JavaApplication3/nbproject/private/
/Processing/orb_plot_progression/spherePlot006_oop_java/application.windows64/JavaApplication3/build/
#Peter added the following: Add as needed.
/Processing/orb_plot_progression/spherePlot007_oop_java/application.windows64/lib/
/Processing/orb_plot_progression/spherePlot007_oop_java/application.windows32/lib/

File - New Project...
Categories: Java; Projects: Java Application -> Next >
Project Name: <Doesn't matter but will create a directory under the Project Location path
Project Location: application.windows64 <e.g. D:\data\code\viz_2\Visualization-2\Processing\orb_plot_progression\spherePlot007_oop_java\application.windows64>
Uncheck Create Main Class

Right click on Project Name (under Projects tab that should have been created) - <Project Name>- Properties
Categories:
Sources - (Source Package Folders) Add Folder ... [up one then select "sources" folder]
Sources - (Source Package Folders) Add Folder ... [up one then select "data" folder]
(Optional) can remove the default "src" folder from net beans.

Under Project
-Right click on Libraries (first time) Create.. (button) [As needed if already created, just select the Processing Library]
Library Name: Processing_64_3_3_2
Classpath: Add JAR/folder (button) (Based on what Processing exported to the lib folder)
Add the following
..\processing-3.3.2-windows64\processing-3.3.2\core\library\core.jar
..\processing-3.3.2-windows64\processing-3.3.2\core\library\gluegen-rt.jar
..\processing-3.3.2-windows64\processing-3.3.2\core\library\jogl-all-natives-windows-i586.jar
..\processing-3.3.2-windows64\processing-3.3.2\core\library\jogl-all.jar

Find the source directory under <Project Name> then the Java File which should have the static public void main
(e.g. spherePlot007_oop_java.java) Right Click and Run File.


An eclipse reference to manually convert from processing to Eclipse: https://processing.org/tutorials/eclipse/
Note: 
Per this https://forum.processing.org/one/topic/convert-java-to-pde.html
If you want to go back, need to do it by hand. (just kind of use the tutorial in reverse, I suppose.
also, can look at Profoessor Ida's video https://2ds.datascience.smu.edu/mod/page/view.php?id=4854 (if you were in section 402).  
With this process documented above, Processing export already appears to do the conversion of PDE to java
for you. 
the converted source code will live in this location:
\Processing\orb_plot_progression\spherePlot007_oop_java\application.windows64\source
and the steps above assume your netbeans project will use that location for your source.
Not sure if there is any good reason, to want to go back to the processng world, but if you do, make sure you manually 
copy any changes back to your original PDE at the root sketch directory. In this particular case:
D:\data\code\viz_2\Visualization-2\Processing\orb_plot_progression\spherePlot007_oop_java\spherePlot007_oop_java.pde


