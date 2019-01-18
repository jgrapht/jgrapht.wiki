This page contains various project ideas related to the JGraphT library regarding the [2019 Google Summer of Code](https://developers.google.com/open-source/gsoc). 

## Why Choose JGraphT?

JGraphT is a [popular](http://mvnrepository.com/artifact/org.jgrapht/jgrapht-core/usages) open-source Java library that provides mathematical graph-theory objects and algorithms. Here's what students can expect from collaborating with us:

 - [write code for a mature and stable project](https://www.openhub.net/p/jgrapht), used by numerous organizations worldwide in their production systems
 - write highly efficient code using Java 8 features
 - implement highly efficient data structures and algorithms
 - do all your work on Github with review and support from a community of experts in the field
 - graphs are fun!

## GSoC 2018
JGraphT was accepted as a mentoring organization [for GSoC 2018](https://summerofcode.withgoogle.com/archive/2018/organizations/5956298361274368/). GSoC 2018 was highly successful for JGraphT: we had a 100% pass rate of our students. Below are their project descriptions, as well as their project proposals we accepted during the student selection phase. These proposals may serve as an example to write your own proposal.

   - [Kolmogorov's Blossom V algorithm for solving minimum weight perfect matching problem in general graphs](https://medium.com/@timofey.chudakov/gsoc-2018-minimum-weight-perfect-matching-jgrapht-669ae59a1e) by [Timofey Chudakov](https://github.com/Toptachamann)
      * [Accepted project proposal](
https://drive.google.com/open?id=10_p8ljeg_hk_WLf3cXOSoa30tErY-clF)
   - [Enhanced support for trees](https://medium.com/@valexandru2011/gsoc-2018-enhanced-support-for-trees-jgrapht-cfb3c257038) by [Alexandru Văleanu](https://github.com/AlexandruValeanu)
      * [Accepted project proposal](
https://drive.google.com/open?id=1QczVRmA9SCEA8F7Hjc5dwrBk-xfv6m5j)

## GSoC 2019 Application Process
0. Sign up for our GSOC mailing list: https://groups.google.com/forum/#!forum/jgrapht-gsoc
1. Read the [wiki](https://github.com/jgrapht/jgrapht/wiki) and get familiar with our [codebase](https://github.com/jgrapht/jgrapht)
2. Complete the warmup assignment. This simple exercise increases your familiarity with our project, and ensures that your development environments are setup correctly. Notice that completing this exercise is not a speed contest!
3. Fill out the [google form](https://goo.gl/forms/sz6zWxe0VPboTPVy2). This form collects a limited amount of information including (1) your name, (2) your e-mail address and (3) a link to the solution of your warmup assignment. This information is treated confidentially, and will be deleted after the GSoC application phase has ended.
4. Start contributing. Last year's accepted candidates already made significant contributions to the library during the application phase. A list of potential tasks can be found [here](https://github.com/jgrapht/jgrapht/wiki/Open-tasks%2C-projects-and--collaboration-ideas). In addition you are welcome to propose your own ideas, e.g. based on your own experience, algorithms you used in your own research projects/studied in class, or functionality you encountered in other mathematical libraries but is missing from JGraphT. Make sure you do read our [contributor guidelines](https://github.com/jgrapht/jgrapht/wiki/Become-a-Contributor). 
5. Start working on your GSoC project proposal. Use the aforementioned examples to get an idea of what is expected. Do not underestimate the time it takes the write a solid proposal. You are welcome to propose your own project, or to work on an idea from our project list. 


## GSoC proposal writing
Writing a good proposal is a time-consuming and challenging process. This subsection provides some guidelines to help you structure this process. 


## Project ideas (WORK IN PROGRESS)

___
### Improvements of I/O package

The input/output package needs the addition of a few more importers/exporters.

#### Expected results

Class [GraphMLImporter](https://github.com/jgrapht/jgrapht/blob/master/jgrapht-io/src/main/java/org/jgrapht/io/GraphMLImporter.java) supports GraphML version 1.0. Add subclasses for the following cases:
   - GraphML version 1.1
   - SVG extensions
   - yEd extensions (ygraphml)

Add support for Pajek. See this [document](http://vlado.fmf.uni-lj.si/pub/networks/pajek/doc/draweps.htm) for the format's description.
   - Add Pajek exporter
   - Add Pajek importer, using antlr for the parser. 

Add support for [XGMML](http://wiki.cytoscape.org/XGMML)

#### Knowledge prerequisite

Java, ANTLR

#### Skill Level

Medium

___
### Shortest Path Algorithms

Improve the extensive support for shortest paths that JGraphT provides by implementing a few more specialized algorithms.

   - Implement Bidirectional A*. We already have a bidirectional Dijkstra implementation. Some additional care is needed to implement properly the termination criteria in the case of A*.
   - Implement shortest path algorithms for large scale (transportation) networks.
      * Comparison of algorithms can be found in the paper [Route Planning in Transportation Networks](https://arxiv.org/pdf/1504.05140.pdf)
      * transit node routing (Bast et al), [contraction hierarchies](https://en.wikipedia.org/wiki/Contraction_hierarchies), A-star in combination with arc flags and landmarks (Goldberg et al, see: [[1]](http://www.fabianfuchs.com/fabianfuchs_ALT.pdf), [[2]](https://ad-wiki.informatik.uni-freiburg.de/teaching/EfficientRoutePlanningSS2012)), etc


#### Expected results

Advanced routing algorithms

#### Knowledge prerequisite

Java and the ability to read and understand research papers

#### Skill Level

Hard

___
### Graph Generators & Named Graphs

Add some additional graph generators which are commonly used in the graph world. 

   - Add faster Gnp generator for sparse graphs (see Vladimir Batagelj and Ulrik Brandes, “Efficient generation of large random networks”, Phys. Rev. E, 71, 036113, 2005). The library already contains a basic Gnp generator, but this one is needed for very large graphs.
   - Add named graphs. The result should be: `Graph<V,E> graph=NamedGraphs.PetersenGraph();` An overview of many named graphs can be found here: [sage](http://doc.sagemath.org/html/en/reference/graphs/sage/graphs/graph_generators.html#sage.graphs.graph_generators.GraphGenerators.ButterflyGraph). Note that the sage implementation is open source, so we might be able to reuse their named graph definitions.

#### Expected results

Additional graph generators and static methods for the construction of special named graphs.

#### Knowledge prerequisite

Java

#### Skill Level

Medium

___
### Coloring Algorithms

JGraphT contains a largely untested and experimental implementation of the backtracking algorithm of Brown. The project is to revise, refactor, and test the current Brown backtracking algorithm, then finally move the stable version out of the experimental package. 
Even better would be to implement the improved backtracking algorithm by Brélaz. See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details.

#### Expected results

An exact backtracking coloring algorithm.

#### Knowledge prerequisite

Java

#### Skill Level

Medium-Hard

___
### Improve the cycles support of JGraphT

The JGraphT library has a cycles package with basic algorithmic support. Two main tasks are involved:

   - Add interface which returns cycles as list of edges or a GraphPath and change the 4 algorithms to follow the interface.
   - Add algorithm to compute the girth of a graph. In undirected graphs, the girth is the length of the shortest cycle or INF if the graph has no cycle. In digraphs, the girth is the length of the shortest directed cycle. For a O(nm) algorithm, see http://webcourse.cs.technion.ac.il/234247/Winter2003-2004/ho/WCFiles/Girth.pdf. For an algorithm with an average n^2 runtime complexity, see Itai, A. Rodeh, M. Finding a minimum circuit in a graph.

#### Expected results

Better support for finding cycles.

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers

#### Skill Level

Medium-Hard

___
### Test graph invariants such as planarity, k-connected, etc.

JGraphT is currently missing code to test for various standard types of graphs such as planar, line, chordal, k-connected graphs.

   - Add an algorithm which tests for planarity of a graph. If the graph is planar, then provide a graph embedding. This algorithm may also provide a method to check whether the graph contains for instance a Kuratowski subgraph (not containing such a subgraph is a necessary condition for planarity). Add to the class `GraphTests` a boolean method `isPlanar`.
   - Add method `isLineGraph` to `GraphTests` class
   - Add a method to compute a line graph from a given graph and vice versa
   - Add to the class `GraphTests` a boolean method `isChordal`
   - Add method to `GraphTests` to check whether a graph is k-connected
   - Add algorithms to find the edge-connectivity and vertex connectivity of a graph. A good starting point is the paper "Computing Vertex Connectivity: New Bounds from Old Techniques" by Henzinger, Rao, Gabow, 2000
   - Add a method to test whether a graph is a median graph (https://en.wikipedia.org/wiki/Median_graph)

#### Expected results

Additional algorithms which test whether a graph satisfies certain invariants.

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers

#### Skill Level

Medium-Hard

___
### Parallel Data Structures
Develop a thread-safe graph implementation, which implements the `Graph` interface. Read/write operations should be performed as efficient as possible.

#### Expected results
Thread-safe graph implementation

#### Knowledge prerequisite

Java, with a strong emphasis on parallelism.

#### Skill Level

Medium

___
### Parallel graph algorithms
Implementation of various classical, parallel algorithms for graphs. The goal of this project is to harness the power of multi-threaded CPUs. Examples of such algorithms are:
  - Meyer's and Sander's delta-stepping (https://www.cs.utexas.edu/~pingali/CS395T/2012sp/papers/delta-stepping.pdf)
  - M. Luby, A Simple Parallel Algorithm for the Maximal Independent Set Problem

Some material wrt parallel computing, algorithms, common synchronization techniques etc can be found here: http://www-users.cs.umn.edu/~karypis/parbook/

#### Expected results

Additional algorithms which benefit from multiple threads. In addition, some experiments should be performed to assess how well the algorithm scales with respect to the number of threads.

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers. 

#### Skill Level

Medium-Hard

___
### Graph Drawing Algorithms

As graph visualization is becoming more and more important, we would like to include some basic support for
[Graph drawing](https://en.wikipedia.org/wiki/Graph_drawing) in the library. The goal of this project is to
correctly model basic problems like 2d and 3d embeddings, book embeddings, etc. 
This project may include implementing a straight line planar graph embedding algorithm. The Schnyder's algorithm is one of these. Usually, planar graph embeddings are stored in specific data structures to enable users query them efficiently, iterate over the planar faces. Designing these data structures may also be involved in the project.


#### Expected results

Basic interfaces and classes for graph layouts and a few classic graph layout algorithms such as force-based layout, circular layout, etc. See also the Wolfram [introduction](http://reference.wolfram.com/language/tutorial/GraphDrawingIntroduction.html) on the subject.

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers.

#### Skill Level

Medium

___
### Enhance support for network flows

* Implement the network simplex algorithm for minimum cost flow
* Implement the cost scaling algorithm for minimum cost flow
* Improve the existing capacity scaling successive shortest path algorithm (see Ravindra K. Ahuja, Thomas L. Magnantl. James B. Orlin. Network Flows. Chapter 10: repeated capacity scaling algorithm and enhanced capacity scaling algorithm)
* Check the performance improvement

### Expected results

Faster algorithms for minimum cost flow problem

### Knowledge prerequisite

Linear programming and duality theory

### Skill level 

Hard

___
### Graph Edit Distance

The Graph Edit Distance (GED) between two graphs G and G' is defined as the minimum number of elementary operations (vertex and edge insertion/deletion/substitution) required to transform graph G into G'. Computing the GED is known to be NP-hard for most graph types. Nevertheless, there exist a number of exact algorithms, as well as several efficient approximation methods. A good starting point is the wiki page https://en.wikipedia.org/wiki/Graph_edit_distance, and in particular the references at the bottom. Also the book Structural Pattern Recognition with Graph Edit Distance (https://link.springer.com/book/10.1007%2F978-3-319-27252-8)

#### Expected results

Implementation of exact and approximate algorithms to compute the GED

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers.

#### Skill Level

Hard
___
### Very Large Graph Algorithms
Many conventional algorithms are simply too expensive to run on very large graphs (VLGs).  VLGs are frequently encountered in the context of social networks, communication networks, or computational biology. To resolve this, very fast heuristics, or approximation methods are needed. Some approximation algorithms rely on sampling small chunks of the graph (say k vertices at a time) and utilize statistical properties of the sampled areas. Deciding whether a large graph is 7-colorable, computing a vertex cover, or deciding whether a graph is planar are all very hard to accomplish. Some decision problems on large graphs can be expressed with an adjustable confidence interval, e.g. "with 99.95% certainty, this graph is bipartite". The level of confidence required directly affects the computational effort involved.
A good starting point is this easy-to-read presentation: -
 - http://www.cs.huji.ac.il/~nati/PAPERS/reading_big_graphs.pdf
 - Also some books on 'network biology' could provide some useful references. 
 - Lovasz, L. Very Large Graphs, https://arxiv.org/pdf/0902.0132.pdf
 - Practical algorithms for triangle computations in very large (sparse (power-law)) graphs, https://www-complexnetworks.lip6.fr/~latapy/Publis/triangles_short.pdf
 - On maximum clique problems in very large graphs, http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.17.5786&rep=rep1&type=pdf
This is a relatively young research area, so some research has to be devoted to identifying well-established algorithms and procedures for VLGs (the above references may not be very good in terms of algorithmic quality).

#### Expected results
 - Implementation of algorithms for very large graphs
 - Some feedback on how jgrapht scales for large graphs. What are the bottlenecks?
 - Recommendations of a potential follow-up project: limitations encountered, algorithms which are missing?

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers.

#### Skill Level
Medium/hard
___
### Project `Open`
Aside from the previously stated projects, we welcoming additional graph-theoretical projects. Open projects will be evaluated based on their relevance, scope, applicability and user interest. Note that new (algorithmic) projects must be based on well-established algorithms, or accepted papers in respected academic journals. 

