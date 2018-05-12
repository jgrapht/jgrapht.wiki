### work in progress by vivek talreja ###
**To do:**
- Complete instructions for netbeans
- add instructions on how to run the demo classes, or how to modify and run them.

This tutorial explains How to use JGraphT in your projects such that you can create graphs based on: Strings, URLs, XML documents, etc. You can even create graphs of graphs! First, follow the General Instructions. Then follow the guidelines for the IDE of your choice.

## General Instructions ##

To use JGraphT in your projects there are two downloads, with the desired version of JGraphT:

* Windows-based systems - [jgrapht-1.1.0.zip](http://prdownloads.sourceforge.net/jgrapht/jgrapht-1.1.0.zip?download)
* Linux/Unix-based systems - [jgrapht-1.1.0.tar.gz](http://prdownloads.sourceforge.net/jgrapht/jgrapht-1.1.0.tar.gz?download)

Unpack the package to the desired location, for instance `<project_folder>/lib/jgrapht-X.Y.Z` where `X.Y.Z` is the JGraphT version number you downloaded. The downloads contain identical Java source code and a README.md file to help you to get started. Starting with version 1.0.0, JDK 1.8 is required at a minimum (earlier versions with less functionality can be used on older JDK's/JRE's).

The JavaDoc files are available online. They are also included in the downloads so you can view them locally.

Follow the instructions for your specific IDE:
* [Eclipse](#developing-using-eclipse)
* [Intellij IDEA](#developing-using-intellij-idea)
* [Netbeans](#developing-using-netbeans)

---

## Developing using Eclipse ##

Initialize Eclipse IDE, (optional not mandatory) use the [latest](http://www.eclipse.org/downloads/) version of Eclipse IDE for Java EE Developers version Neon or Oxygen either.

1. Open up the WorkSpace of your Project, else create new WorkSpace.
2. Make sure you have [Maven plugin](https://github.com/jgrapht/jgrapht/wiki/Maven-Plugin-Installation-Guide) installed in your Eclipse IDE.
3. Create new Project.
   * Go to **File** -> **New** -> **Maven Project**
   * Use default WorkSpace location or browse for other WorkSpace, Click **Next**
   * Select **maven-archetype-quickstart**, Click **Next**
   * Enter **Group Id** : --Any Name--
   * Enter **Artifact Id** : --Any Name--
   * Click **Finish**
4. Right Click on **Project** -> Click **Build Path** -> Select **Configure Build Path.**..
5. Under **Libraries** Tab -> Click on **Add External JARs...**
6. Browse to the Unziped "jgrapht-X.X.0/lib".
7. Select the JARs you want to add to your project. Click **Apply and Close**
   - Under **Referenced Libraries** folder, you can see all the JAR files are imported.
8. Add Dependency in **POM.xml**

```
  <groupId>org.jgrapht</groupId>
  <artifactId>jgrapht-core</artifactId>
  <version>1.1.0</version>
```

Now you can import any JGraphT library in your source Project simply using (import import org.jgraph.class_Name.*;) statements.


## Developing using IntelliJ IDEA ##
These instructions assume that you are starting a new Java project, or you have an existing java project. Notice that JGraphT requires Java 8.

### Importing JGraphT through Maven (preferred)
The general instructions to import a library through maven in IntelliJ can be found [here](https://www.jetbrains.com/help/idea/library.html)
1. In IntelliJ IDEA, libraries can be defined in the **Project Structure** dialog. **Go to File | Project Structure**, or press **Ctrl+Shift+Alt+S**
2. To define a project library, select **Libraries** under the Project Settings section.
3. Click the **green +** sign, and select **From Maven**.
4. In the **Download Library From Maven Repository** window, type `org.jgrapht` into the search bar and hit enter. After the search completes, you can select the drop-down button on the search bar and select the desired library module. In most cases, you want at least the core package: `org.jgrapht:jgrapht-core:X.Y.Z`, where `X.Y.Z` is the desired version, e.g. `org.jgrapht:jgrapht-core:1.0.1`. Next, click **ok** twice. 
5. _OPTIONAL_: add documentation. In the **Project Structure Screen**, select the jgrapht package you added, and click the **green +** on the right most panel, select the desired `*-javadoc.jar` and hit **ok**.
6. Back in the **Project Structure** screen, click **apply**, and **ok**. You can now use JGraphT in your code. In the Project overview, you can see JGraphT under **External Libraries**.
7. _OPTIONAL_: repeat steps 1-4 to import additional JGraphT modules, e.g. `org.jgrapht:jgrapht-io:X.Y.Z`. 

### Importing JGraphT as a Jar. 
In general it is preferable to download JGraphT through Maven, since this approach will automatically download and manage the necessary dependencies for you.
1. [Download](https://sourceforge.net/projects/jgrapht/) the desired version of JGraphT, and unpack to the desired location, for instance `<project_folder>/lib/jgrapht-X.Y.Z` where `X.Y.Z` is the JGraphT version number you downloaded.
2. In IntelliJ IDEA, libraries can be defined in the **Project Structure** dialog. Go to **File | Project Structure**, or press **Ctrl+Shift+Alt+S**
3. To define a project library, select **Libraries** under the Project Settings section.
4. Click the **green +** sign, and select **Java**. Browse to the location where you unpacked jgrapht, and select the desired package inside the lib folder, e.g. `<project_folder>/lib/jgrapht-X.Y.Z/lib/jgrapht-core-X.Y.Z.jar`. Next, click **ok** twice. 
5. _OPTIONAL_: add documentation. In the **Project Structure Screen**, select the jgrapht package you added, and click the **green +** on the right most panel. Select the `javadoc` folder inside the extracted JGraphT folder and click **ok**.
6. Back in the **Project Structure** screen, click **apply**, and **ok**. You can now use JGraphT in your code. In the Project overview, you can see JGraphT under **External Libraries**.
7. _OPTIONAL_: repeat steps 1-4 to import additional JGraphT modules, e.g. `org.jgrapht:jgrapht-io:X.Y.Z`. Notice that some jar files have an 'uber' prefix; these jars contain precompiled dependencies. Use an 'uber' jar if you do not want to download/manage any dependencies yourself.

## Developing using Netbeans ##

Initialize Netbeans IDE, (optional not mandatory) use the [latest](https://netbeans.org/downloads/) version of Netbeans for Java EE Developers version 7.2 or above. These instructions assume that you are starting a new Java project, or you have an existing java project. Notice that JGraphT requires Java 8.

### Importing JGraphT through Maven (preferred)

1. Open up the Netbeans IDE for your Project.
Choose File > New Project (Ctrl-Shift-N) to open the New Project wizard.
Select NetBeans Application from the Maven category:

2. Make sure you have Maven plugin installed in your Netbeans IDE, if not you could download from [here] (https://platform.netbeans.org/tutorials/nbm-maven-quickstart.html).
3. Create new Project.
   * Go to **File** -> **New Project (Ctrl-Shift-N)**
   * Select **Java Application** from the **Maven** category -> Click **Next**
   * Type 'Any Name' for the Project Name and set the Project Location to an appropriate folder on your system.
   * keep the default values of the Maven settings, such as the group ID, Version, Package as it is.
   * click **Finish**
4. To add JGraphT libraries to your project you could follow either of this two steps,
a. Add external dependencies
   * Expand your project in Projects tab, right click on **Dependencies** -> click **Add Dependency...**
   * search for JGraphT in Query field -> Select **org.jgrapht : jgrapht-core**.
   * Under this select **1.1.1-SNAPSHOT[jar] -local**

Right Click on **Project** -> Click **Build Path** -> Select **Configure Build Path.**..
5. Under **Libraries** Tab -> Click on **Add External JARs...**
6. Browse to the Unziped "jgrapht-X.X.0/lib".
7. Select the JARs you want to add to your project. Click **Apply and Close**
   - Under **Referenced Libraries** folder, you can see all the JAR files are imported.
8. Add Dependency in **POM.xml**

```
  <groupId>org.jgrapht</groupId>
  <artifactId>jgrapht-core</artifactId>
  <version>1.1.0</version>
```

Now you can import any JGraphT library in your source Project simply using (import import org.jgraph.class_Name.*;) statements.
