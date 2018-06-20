
This tutorial explains how to setup a new project which has JGraphT as a dependency.

## Eclipse ##

We provide a JGraphT Maven archetype which can be used to generate a brand new JGraphT project. Make sure that
your Eclipse installation has Maven support. This is the default if you download the JEE version.

1. Open Eclipse and create a new workspace.

2. Open maven preferences. Go to `Windows -> Preferences -> Maven -> Archetypes`

   [[images/Maven-archetype-option-in-eclipse.png|"Archetype option"]]

3. Click on Add Remote Catalog button. 

   Fill the catalog file as `http://repo1.maven.org/maven2/archetype-catalog.xml` and some custom description.

   [[images/Fill-Archetype-URL-and-name.png|"Archetype Catalog URL"]]

4. Create a new Maven project. Go to `File -> New -> Maven Project` then press `Next` and fill out the filter 
textfield using `org.jgrapht`.

   [[images/Select-archetype.png||Select Archetype]

   Select the `maven-archetype-jgrapht` and click `Next`.

5. Your new project should be ready.
   
   [[images/ReadyProject.png||Project]

Happy Coding!




