# PALM Installation Guideline

## Setting Up Environment

### IDE

Choosing a right IDE is one important step on project development. PALM was developed with Eclipse IDE. It is recommended that you download the eclipse IDE from here [part1](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.001 "EclipseIDE part 1"), [part2](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.002 "EclipseIDE part 2"), [part3](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.003 "EclipseIDE part 3"), [part4](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.004 "EclipseIDE part 4"), [part5](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.005 "EclipseIDE part 5"), [part6](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.006 "EclipseIDE part 6"), [part7](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.007 "EclipseIDE part 7"), [part8](http://palm-toolkit.github.io/palm-project/IDE/EclipseMarsAndWorkspace.7z.008 "EclipseIDE part 8"), since this EclipseIDE contains all necessary plugins (Spring, Freemarker, etc) and configuration (code formatter, line break setting, etc). Use [7zip](http://www.7-zip.org/download.html "7zip download") to merge the files.

**Configuring the EclipseIDE** 

If you use eclipse IDE downloaded from links above, you also need to use the *workspace* folder included on the archive. Nevertheless, you still need to check the following configurations and added your RSA public key to Github.

***- Configuring Code Formatter***

In order to make your code clean and readable and enable eclipse IDE to automatically reformat your code. Please check and enable the following:

*Code Style Formatter* 

On the Eclipse Preference go to Java->Code Style->Formatter and make sure that *STS_Formatter* is active. See image below.
![Setting up Eclipse preferences - code style formatter](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-preferences-java-code-formatter.jpg)

If your configuration is different with the image above, you need to import the code-formatter. You can download the code-formatter from [here](http://palm-toolkit.github.io/palm-project/guideline/formatter/STS_Formatter.xml "Eclipse code formatter").

*Save Action*

Enable Eclipse IDE to automatically format the edited lines when the file is saved. Java->Editor->Save Actions
![Setting up Eclipse preferences -  save action](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-preferences-java-editor-saveaction.jpg)

***- Configuring Workspace New Line Encoding***

The new line encoding and format must be consistent to make the compare file functionality working properly. Please configure the workspace encoding as follows (General -> Workspace):
![Setting up Eclipse preferences -  workspace encoding](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-preferences-workspace-encoding.jpg)

***- Configuring Your SSH key and Add it to GitHub***

In order to interact easily to GitHUb (clone, commit, pull, push, etc.) you need to generate, store and add your SSH key to your GitHub account.
![Setting up Eclipse preferences -  generate SSH key](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-preferences-ssh-key.jpg)

###Database

PALM uses MySQL relational database. You can choose either MySQL or MariaDB database. MariaDB is a one good choice, since it is similar to MySQL but generally more faster and powerful.

In order to easily host the compiled project on *Lanzarote* server. It is advised for you to create a new database and database user locally with username and database name `nugraha`, and database collation `utf8_general_ci` and password [*******](mailto:umair.muslim@rwth-aachen.de "mailto:umair.muslim@rwth-aachen.de").

Every time you compile/run the project. Hibernate will check and update the database schema. Nevertheless, you need to import the database dump once, since the dump contains some configurations and widgets. You can find the database dump [here](http://palm-toolkit.github.io/palm-project/Database/nugraha_20160509.sql.zip). 

###Git

Since PALM uses Git for its version control and it is also hosted on GitHub. If you are a RWTH student and working on PALM for your master thesis/research, in order to get access for modifying code on PALM project, you need to be added as the project owner. Please contact [me](mailto:umair.muslim@rwth-aachen.de "mailto:umair.muslim@rwth-aachen.de") to do so.

In addition, you may install one or several Git clients on your local system. One recommendation is to install [SourceTree](https://www.sourcetreeapp.com/ "SourceTree"), since it is easy to use, reliable and powerful. 
![Source Tree](http://palm-toolkit.github.io/palm-project/guideline/images/Git-SourceTree.jpg)

Eclipse IDE also has installed Git plugin called eGit. But it does not provide good branching information, visualization and less reliable.

***- Configuring Git global setting***

Please change your git configuration to not do automatically CRLF, for cross-platform usage. This is done by executed this Git global config on Git console. This is important for comparing the committed code.
 
    git config --global core.autocrlf false
    git config --global core.eol lf


###Maven

Maven is used on PALM project to manage the project (build strategy, JavaDoc generation, dependencies, etc.). By default Maven 3.X.X is already included in Eclipse IDE. This embedded Maven is probably sufficient for managing the project. If not, you probably need to install and configure Maven manually on your local system.


## Cloning PALM Project from GitHub

You need to clone all 7 PALM projects and a Mallet project form [PALM-Toolkit GitHub page](https://github.com/palm-toolkit "PALM Toolkit GitHub page") to your local Git repo.

For each of the following projects, clone them one by one using Eclipse IDE from Git perspective.

- palm-project (select **development** as initial branch)
- palm-model (select **development** as initial branch)
- palm-persistence-api (select **development** as initial branch)
- palm-persistence-relational (select **development** as initial branch)
- palm-analytics (select **development** as initial branch)
- palm-core (select **development** as initial branch)
- palm-web (select **development** as initial branch)
- mallet (select **master** as initial branch) - Uses for Topic Modeling by *Piro Lena*

Follow the following steps for each project.

1. Visit project repo page on GitHub and copy SSH link.
![Clone project 1](http://palm-toolkit.github.io/palm-project/guideline/images/CloneProject1.png)

2. Open Git perspective on Eclipse and clone the projects
![Clone project 2](http://palm-toolkit.github.io/palm-project/guideline/images/CloneProject2.png)

3. Clone only the necessary branches (master and development branches)
![Clone project 3](http://palm-toolkit.github.io/palm-project/guideline/images/CloneProject3.png)

4. Select development as initial branch or master branch if development branch is not exist
![Clone project 4](http://palm-toolkit.github.io/palm-project/guideline/images/CloneProject4.png)

## Importing the project

After cloning, the projects are exist on your local git repo. You need to import the project one by one into your Eclipse workspace, for each project from Eclipse Git perspective do the following:

1. Right click on the project list and select **Import Projects...**
2. There will be a Project Import Wizard dialog, select **Import as general project**
![Import project 1](http://palm-toolkit.github.io/palm-project/guideline/images/ImpoerProject1.png)
3. After project is imported, configure project as **Mavem Project**, by right click on each project on Spring perspective, select **Configure -> Convert to Maven Project** 

At the end, you should have a project state like image below on your Eclipse's Spring perspective.

![Initial State](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-spring-initial-state.jpg)


## Running the project

You need to configure the following before running/debugging PALM project (Maven build strategy and JDK compiler version). After you configure everything you can try to run PALM project. If everything goes well, then PALM can be accessible from the following address *localhost:8081/palm*

### Maven Build (Eclipse Run/Debug -> Configuration -> Main Tab)

Use this configuration to run PALM from Eclipse Maven build.
![Maven Build](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-run-state.jpg)


### Java Compiler Version (Eclipse Run/Debug -> Configuration -> JRE Tab)

PALM is a Java project you need to have Java SE 7  installed and configured on your system. Currently the project is configured to use Java 1.7 (Java SE 7). You can change the Java version to the newest version, if it is necessary (probably in order to improve performance and security). In fact, PALM has been successfully tested for running on Java SE 8. 

In order to change the Java version on the project, you need to change *pom.xml* on parent module *palm-project* and change the value of variable *&lt;jdk.version&gt;* in the *properties* section. Do not forget also to configure or to change the Java compiler version on Maven Build configuration. See picture below.
![Setting up java version maven](http://palm-toolkit.github.io/palm-project/guideline/images/IDE-eclipse-maven-build.jpg) 
