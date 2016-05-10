# PALM Installation Guideline

## Setting Up Environment

### Java Version

PALM is a Java project you need to have Java SE 7  installed and configured on your system. Currently the project is configured to use Java 1.7 (Java SE 7). You can change the Java version to the newest version, if it is necessary (probably in order to improve performance and security). In fact, PALM has been successfully tested for running on Java SE 8. 

In order to change the Java version on the project, you need to change *pom.xml* on parent module *palm-project* and change the value of variable *&lt;jdk.version&gt;* in the *properties* section. Do not forget also to configure or to change the Java compiler version on Maven Build configuration. See picture below.
![Setting up java version maven](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-maven-build.jpg)

### IDE

Choosing a right IDE is one important step on project development. PALM was developed with Eclipse IDE. It is recommended that you download the eclipse IDE from here [part1](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.001 "EclipseIDE part 1"), [part2](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.002 "EclipseIDE part 2"), [part3](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.003 "EclipseIDE part 3"), [part4](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.004 "EclipseIDE part 4"), [part5](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.005 "EclipseIDE part 5"), [part6](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.006 "EclipseIDE part 6"), [part7](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.007 "EclipseIDE part 7"), [part8](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.008 "EclipseIDE part 8"), since this EclipseIDE contains all necessary plugins (Spring, Freemarker, etc) and configuration (code formatter, line break setting, etc). Use [7zip](http://www.7-zip.org/download.html "7zip download") to merge the files.

###Database

Every time you compile/run the project. Hibernate will check and update the database schema. Nevertheless, you need to import the database dump once, since the dump contains some configurations and widgets. You can find the database dump [here](http://palm-toolkit.github.io/palm-project/Database/nugraha_20160509.sql.zip). 
In order to easily host the compiled project on *Lanzarote* server. It is advised for you to create a new database and database user 
called `nugraha`, with database collation `utf8_general_ci` and password [*******](mailto:sigit.nugraha@rwth-aachen.de "mailto:sigit.nugraha@rwth-aachen.de").
