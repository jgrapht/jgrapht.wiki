### work in progress by vivek talreja ###

This tutorial explains How to use JGraphT in your projects such that you can create graphs based on: Strings, URLs, XML documents, etc. You can even create graphs of graphs! First, follow the General Instructions. Then follow the guidelines for the IDE of your choice.

## General Instructions ##

To use JGraphT, starting with version 1.0.0, JDK 1.8 is required at a minimum (earlier versions with less functionality can be used on older JDK's/JRE's). JavaDoc files of the latest release are available [online](http://www.jgrapht.org/javadoc). Version specific javadoc can be downloaded for offline usage from our [downloads](https://sourceforge.net/projects/jgrapht/files/JGraphT/) page. A [readme](https://github.com/jgrapht/jgrapht/blob/master/README.md) containing basic information to get you started, is bundled with each release.

To **use** JGraphT as a dependency in your project, follow the instructions for your specific IDE below:
* [Eclipse](#developing-using-eclipse)
* [Intellij IDEA](#developing-using-intellij-idea)
* [Netbeans](#developing-using-netbeans)

Remember to [[cite|How-to-cite-JGraphT]] JGraphT in your book, paper, website, technical report if your work relies on JGraphT. This helps us track how JGraphT is used, and acknowledges the work that many JGraphT developers have put into the project.

## Running JGraphT demos ##
JGraphT has a demo package `org.jgrapht.demo` which includes small demo applications. These classes provide a good starting point to learn how to work with JGraphT. Moreover, all classes come with corresponding test classes. These test classes provide a valuable source of usage examples (see the [source code](https://github.com/jgrapht/jgrapht/releases) of your desired JGraphT release).

To run the graph visualization demo from the downloaded release, try executing this command in the lib directory:
```
java -jar jgrapht-demo-x.y.z.jar
```
To run a different demo class, use:
```
java -cp jgrapht-demo-x.y.z.jar org.jgrapht.demo.<DemoName>
For instance:
java -cp jgrapht-demo-1.1.0.jar org.jgrapht.demo.CompleteGraphDemo
```
If you want more control over the demo's, e.g. you want to play around and make modifications, it is recommended that you first [download](https://github.com/jgrapht/jgrapht/releases) the source code of your desired version, or, alternatively, [download](https://github.com/jgrapht/jgrapht/archive/master.zip) the master branch. Next, follow the instructions for your specific IDE (skip the instructions pertaining the Java formatting rules and imports styles):
* [[Intellij IDEA|How-to-setup-your-development-environment-for-JGraphT#developing-using-intellij-idea]]
* [[Eclipse|How-to-setup-your-development-environment-for-JGraphT#developing-using-eclipse]]
* [[Netbeans|How-to-setup-your-development-environment-for-JGraphT#developing-using-netbeans]]

---

## Developing using Eclipse ##

These instructions are for [Eclipse IDE](http://www.eclipse.org/downloads/) versions Neon, Oxygen or later.

### Importing JGraphT through Maven (preferred)

5. Once indexing is complete, Right-click on the project -> **Maven** -> **Add Dependency** and start typing the name of the project you want to import (such as "hibernate").

The search results will auto-fill in the "Search Results" box below.

1. Open up the Workspace of your Project, else create new Workspace.
2. Make sure you have [Maven plugin](https://github.com/jgrapht/jgrapht/wiki/Maven-Plugin-Installation-Guide) installed in your Eclipse IDE.
3. On the top menu bar, open **Window** -> **Show View** -> **Other**
4. In the Show View window, open **Maven** -> **Maven Repositories**
![](https://i.stack.imgur.com/9CMXO.png)
5. In the window that appears, right-click on **Global Repositories** and select **Go Into**
6. Right-click on "**central** (http://repo.maven.apache.org/maven2)" and select "**Rebuild Index**"
* In eclipse, this step will take a long time to complete (Consider using Intellij IDE instead...)
7. Create a new Project.
   * Go to **File** -> **New** -> **Other** -> **Maven Project**
   * Use default Workspace location or select an alternative Workspace, Click **Next**
   * Select **maven-archetype-quickstart**, Click **Next**
   * Enter **Group Id** : --Any Name--
   * Enter **Artifact Id** : --Any Name--
   * Click **Finish**
8. Right-click your project -> **Maven** -> **add Dependency**. Fill in the desired information under groupID, artifactID, version. At the very least, you want `jgrapht-core`:
```
  <groupId>org.jgrapht</groupId>
  <artifactId>jgrapht-core</artifactId>
  <version>x.y.z</version>
```
where x.y.z is the desired version. Alternatively, you can use the search menu to search for available `jgrapht` components. Notice that snapshot versions of JGraphT do now show up in this menu! For more information, refer to the [readme](https://github.com/jgrapht/jgrapht#using-via-maven)

### Importing JGraphT as a Jar. 
In general it is preferable to download JGraphT through Maven, since this approach will automatically download and manage the necessary dependencies for you.
1. [Download](https://sourceforge.net/projects/jgrapht/) the desired version of JGraphT, and unpack to the desired location, for instance `<workspace>/<project_folder>/lib/jgrapht-X.Y.Z` where `X.Y.Z` is the JGraphT version number you downloaded.
2. Open up the Workspace of your Project, else create new Workspace.
3. Right Click on **Project** -> Click **Build Path** -> Select **Configure Build Path.**..
4. Under **Libraries** Tab -> Click on **Add External JARs...**
5. Browse to the Unzipped "jgrapht-X.Y.Z/lib".
6. Select the JARs you want to add to your project. 
7. _OPTIONAL_: add documentation and sources. Select the drop-down button of any of the dependencies you added. In the **Project Structure Screen**, select the jgrapht package you added. Select **javadoc** -> **edit** -> **javadoc URL** -> **browse** -> select the javadoc folder from the unzipped "jgrapht-X.Y.Z" archive. Similarly, to add the source files, select **source attachment** -> **edit** -> **external location** -> **external folder** -> select the source folder from the unzipped "jgrapht-X.Y.Z" archive.
8. Click **Apply and Close**
   - Under **Referenced Libraries** folder, you can see all the JAR files are imported.


## Developing using IntelliJ IDEA ##
These instructions assume that you are starting a new Java project, or you have an existing java project. Notice that JGraphT requires Java 8.

### Importing JGraphT through Maven (preferred)
The general instructions to import a library through maven in IntelliJ can be found [here](https://www.jetbrains.com/help/idea/library.html). Additional information about the availability of JGraphT through maven can be found [here](https://github.com/jgrapht/jgrapht/blob/master/README.md#using-via-maven).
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

1. Make sure you have Maven plugin installed in your Netbeans IDE, if not you could download from [here](https://platform.netbeans.org/tutorials/nbm-maven-quickstart.html).
2. Create new Project.
   * Go to **File** -> **New Project (Ctrl-Shift-N)**
   * Select **Java Application** from the **Maven** category -> Click **Next**
   * Type 'Any Name' for the Project Name and set the Project Location to an appropriate folder on your system.
   * keep the default values of the Maven settings, such as the group ID, Version, Package.
   * click **Finish**
4. To add JGraphT libraries to your project you could follow either of this two steps,

   **a. Add external dependencies**
      * Expand your project in Projects tab, right click on **Dependencies** -> click **Add Dependency...**
      * search for JGraphT in **Query** field -> Select **org.jgrapht : jgrapht-core**.
      * Under this select **1.1.1-SNAPSHOT[jar] -local**
      * Click **Add**

     b. Add dependency in **POM.xml**
```
   <groupId>org.jgrapht</groupId>
   <artifactId>jgrapht-core</artifactId>
   <version>1.1.0</version>
```
Under **Dependencies** folder, you can see all the JAR files are imported.
### Importing JGraphT as a Jar. 

Now you can import any JGraphT library in your source Project simply using (import import org.jgraph.class_Name.*;) statements.
