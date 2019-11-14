### Install the following
1. Java 8 JDK
2. Java Application Server (Tomcat, Glassfish, JBoss, etc)
3. IDE (Eclipse, netbeans, etc)
4. Install Spring
### Tomcat setup
1. Install Tomcat
2. Test : localhost:8080
3. Windows services: stop the Apache Tomcat Service

### Eclipse setup
1. Unzip the files and copy files to C:\eclipse
2. Setup Server
* In Java EE Perspective
* Bottom Config box - Server Tab - Add Tomcat Server
3. Select Java Perspective
* Navbar - Window - Perspective - Java
* Create a project : spring-demo-one
4. Download Spring JAR files
* www.luv2code.com/downloadspring
* https://repo.spring.io/release/org/springframework/spring/
* Create a new subfolder: lib
* Copy jar files into the lib folder
5. Add Lib folder to the clsspath of the eclipse project
* Go to the name of project: right click for properties
* On the Popup - right hand side panel: Java Build Path: 
* On the Popup - right hand side panel: Select tab: Libraries : Select Button: ADD JARS
* Navigate to the lib folder: select all the JAR files from the Spring library
* NOTICE: the referenced libraries folder appears with the new setting
