# 2	Installation
## 2.1	Requirements
Since Lazy is entirely written in Java you need a Java 1.4 run-time environment installed on your machine (you can get it from Java soft http://java.sun.com). Lazy does not work with Java 1.3 or earlier versions because it uses the new Java encryption scheme.
The Lazy node server is a servlet application. So you need a servlet container (server). You can either use the tomcat servlet container that comes with the Lazy distribution or download a more recent version from (http://jakarta.apache.org/).
## 2.2	Downloading and installing
Download the zip file from http://cui.unige.ch/isi/lazy4/download

1. Unzip or gunzip the file into some directory. This should create a new directory named lazy-x.y (x.y is the version number) that contains the following subdirectories :

admin	Lazy source code of the interactive development and administration hyperspace
bin	scripts to start and manage the Lazy system
doc	documentation
examples	example hyperspaces
hsqldb	the hsql database engine (http://hsqldb.sourceforge.net/ ), with a demo directory that contains the data of the example Web site.
src	the Lazy source code
tomcat 	(part of) the tomcat servlet container from the Apache Jakartaproject (http://jakarta.apache.org/) 
	webapps/lazy contains the lazy web application (including the lazy node server servlet)

NOTE. If you already have a tomcat server on your machine, copy tomcat/webapps/lazy to the webapps directory of your tomcat server and restart tomcat (if required). 

## 2.3	Starting the Lazy system with the example application
Lazy comes with an example web application for a virtual museum. It is comprised of a small database that stores information about works, artists, exhibition, etc. and a set of hypertext nodes (dynamically generated Web pages) to navigate and update the museum. 

### Step 1. Set environment variables
Before running the Lazy system on the example database, you must define the following environment variables:

LAZY_HOME: 	the installation directory of your Lazy system (= the full path of your lazy-x.y directory)

JAVA_HOME: 	your java installation home

TOMCAT_HOME: the home directory of your Tomcat server (set it to $LAZY_HOME/tomcat to use the server that comes with Lazy)

Then you must run a lazyenv script that sets additional variables that depend on these ones.

	

Unix/Linux/MacOSX with bourne shell or bash	

Add the following lines to your .login or .bash_profile:

    export LAZY_HOME=your lazy home directory
    export TOMCAT_HOME=$LAZY_HOME/tomcat
           ### or your own tomcat home
    export JAVA_HOME=your java installation directory
    source $LAZY_HOME/bin/lazyenv.sh


Unix/Linux/MacOSX with cshell	

Place the following lines in your .login or .bash_profile:

export LAZY_HOME=your lazy home directory
export TOMCAT_HOME=$LAZY_HOME/tomcat
       ### or your own tomcat home
export JAVA_HOME=your java installation directory
source $LAZY_HOME/bin/lazyenv.sh

Windows

Place the following lines in your autoexec.bat 

or define these variables in the System > Advanced > Variables settings.

    set LAZY_HOME=your lazy home directory
    --- for instance C:\lazy-4.3 
    set TOMCAT_HOME=%LAZY_HOME%\tomcat
    --- or your own tomcat home
    set JAVA_HOME=your java installation directory
    --- for instance C:\jsdk1.4.1
run %LAZY_HOME%\bin\lazyenv.bat 

Caution. Avoid white spaces and other special characters in these variables, they will probably cause errors when starting the tomcat server.






Step 2. Start the database server
Open a new shell/terminal/command window and make sure the environment variables are correctly set. Then type


Unix/Linux/MacOSX 
	
% runServer.sh



Windows NT/2000/XP	
C:> cd %LAZY_HOME%\bin
C:> lazyenv
C:> runServer	

(do not close the command window!)



Step3. Start the node server (with the provided tomcat servlet container)
Open a new shell/terminal/command window and make sure the environment variables are correctly set. Then type



Unix/Linux/MacOSX 
	
% startns.sh



Windows NT/2000/XP	
C:> cd %LAZY_HOME%\bin
C:> lazyenv
C:> startns	

(do not close the command window!)


This starts the tomcat servlet container, which is a HTTP server that manages servlets. The node server is a servlet (named lazy/ns). 

Step 4. Start browsing the virtual museum
With your preferred Web browser, open the example home page at http://127.0.0.1:8080/lazy and follow the links to the generated nodes (if your Windows machine is not connected to a network, it may take some time before it realizes that it can connect to itself, sometimes more than 1 min., you can also try to stop and restart loading).
You can also choose to explore the Lazy system by following the Lazy Administration link. In this case you'll need to log in as a Lazy administrator (user = admin, password = x).
If you already use ports 8080 and 8007 for another purpose, you can select other ports in the tomcat configuration file $TOMCAT_HOME/conf/server.xml
Step 5. Stop the node server
Open a new shell/terminal/command window and make sure the environment variables are correctly set. Then type


Unix/Linux/MacOSX 
	
% stopns.sh



Windows NT/2000/XP	
C:> cd %LAZY_HOME%\bin
C:> lazyenv
C:> stopns	



