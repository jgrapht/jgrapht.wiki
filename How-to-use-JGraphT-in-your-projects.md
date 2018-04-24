### work in progress by vivek talreja ###

This tutorial explains How to use JGraphT in your projects such that you can create graphs based on: Strings, URLs, XML documents, etc. You can even create graphs of graphs! First, follow the General Instructions. Then follow the guidelines for the IDE of your choice.

## General Instructions ##

To use JGraphT in your projects there are two downloads:

* Windows-based systems - [jgrapht-1.1.0.zip](http://prdownloads.sourceforge.net/jgrapht/jgrapht-1.1.0.zip?download)
* Linux/Unix-based systems - [jgrapht-1.1.0.tar.gz](http://prdownloads.sourceforge.net/jgrapht/jgrapht-1.1.0.tar.gz?download)

The downloads contain identical Java source code and a README.md file to help you to get started. Starting with version 1.0.0, JDK 1.8 is required at a minimum (earlier versions with less functionality can be used on older JDK's/JRE's).

The JavaDoc files are available online. They are also included in the downloads so you can view them locally.

Follow the instructions for your specific IDE:
* [Eclipse](#developing-using-eclipse)
* [Intellij IDEA](#developing-using-intellij-idea)
* [Netbeans](#developing-using-netbeans)

---

## Developing using Eclipse ##

Initialize Eclipse IDE, (optional not mandatory) use the [latest](http://www.eclipse.org/downloads/) version of Eclipse IDE for Java EE Developers version Neon or Oxygen either.

1. Open up the WorkSpace of your Project, else create new WorkSpace.
2. Make sure you have [Maven plugin](https://github.com/Vivek1012/jgrapht/wiki/Maven-Plugin-Installation-Guid) installed in your Eclipse IDE.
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

## Developing using Netbeans ##