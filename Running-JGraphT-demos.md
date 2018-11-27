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
If you want more control over the demos, e.g. you want to play around and make modifications, it is recommended that you first [download](https://github.com/jgrapht/jgrapht/releases) the source code of your desired version, or, alternatively, [download](https://github.com/jgrapht/jgrapht/archive/master.zip) the master branch. Next, follow the instructions for your specific IDE (skip the instructions pertaining the Java formatting rules and imports styles):
* [[Intellij IDEA|How-to-setup-your-development-environment-for-JGraphT#developing-using-intellij-idea]]
* [[Eclipse|How-to-setup-your-development-environment-for-JGraphT#developing-using-eclipse]]
* [[Netbeans|How-to-setup-your-development-environment-for-JGraphT#developing-using-netbeans]]

Currently, the following demos are available (note, this overview is not complete! [[we are revamping the way we publish example code|How-to-add-example-code]]):
* [Hello World](https://jgrapht.org/guide/HelloJGraphT)
* [[DependencyDemo]]
* [[DirectedGraphDemo]]
* [LabeledEdges](https://jgrapht.org/guide/EX-LabeledEdges)
