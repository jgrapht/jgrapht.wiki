This page contains various project ideas related to the JGraphT 
library regarding the [2019 Google Summer of Code](https://developers.google.com/open-source/gsoc).

## Project ideas

### Graph Planarity

Implement an algorithm which tests whether a graph is planar. If the graph is planar, then provide a graph embedding, else, return a Kuratowski subgraph as proof that a planar embedding does not exist.

#### Expected results

Data structure to represent graph embeddings

Algorithm which produces a planar embedding of a graph if such an embedding exists.

#### Knowledge prerequisite

Java and the ability to read and understand research papers

#### Skill Level

Hard

___
### Graph Polynomials

Add algorithms to compute a number of well-known [graph polynomials](https://en.wikipedia.org/wiki/Graph_polynomial). For this we need a new data structure to store, represent and evaluate polynomials. A good starting point would be [Apache commons math](http://commons.apache.org/proper/commons-math/userguide/overview.html) and in particular the classes [PolynomialFunction](http://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/analysis/polynomials/PolynomialFunction.html).

   - Tutte Polynomial: https://en.wikipedia.org/wiki/Tutte_polynomial and Computing Tutte Polynomials. Gary Haggard, David J. Pearce and Gordon Royle. In ACM Transactions on Mathematical Software, Volume 37(3), article 24, 2010. Preprint: http://homepages.ecs.vuw.ac.nz/~djp/files/TOMS10.pdf
   - Chromatic Polynomial: http://mathworld.wolfram.com/ChromaticPolynomial.html. Birkhoff and Lewis, Chromatic Polynomials, Trans. AMS, Vol. 60, p.355–451, 1946.
   - Flow Polynomial: http://mathworld.wolfram.com/FlowPolynomial.html
   - Rank Polynomial: http://mathworld.wolfram.com/RankPolynomial.html
   - Reliability Polynomial: http://mathworld.wolfram.com/ReliabilityPolynomial.html

#### Expected results

Add implementation of data structure to represent graph polynomials

Implement various algorithms which compute and return graph polynomials.

#### Knowledge prerequisite

Java and the ability to read and understand research papers

#### Skill Level

Medium/Hard

___
### Improvements of I/O package

The input/output package needs the addition of a few more importers/exporters.

#### Expected results

Class [GraphMLImporter](https://github.com/jgrapht/jgrapht/blob/master/jgrapht-io/src/main/java/org/jgrapht/io/GraphMLImporter.java) supports GraphML version 1.0. Add subclasses for the following cases:
   - GraphML version 1.1
   - SVG extensions
   - yEd extensions (ygraphml)

Add support for the Matrix Market Exchange Format. See this [document](https://people.sc.fsu.edu/~jburkardt/data/mm/mm.html) for the format.

Add support for Pajek. See this [document](http://vlado.fmf.uni-lj.si/pub/networks/pajek/doc/draweps.htm) for the format's description.
   - Add Pajek exporter
   - Add Pajek importer, using antlr for the parser. 

Add support for [XGMML](http://wiki.cytoscape.org/XGMML)

#### Knowledge prerequisite

Java, ANTLR

#### Skill Level

Medium

___
### Route Planning in Transportation Networks

Improve the extensive support for shortest paths that JGraphT provides by implementing a few more specialized algorithms.
Implement shortest path algorithms for large scale (transportation) networks.
   * Comparison of algorithms can be found in the paper [Route Planning in Transportation Networks](https://arxiv.org/pdf/1504.05140.pdf)
   * transit node routing (Bast et al), [contraction hierarchies](https://en.wikipedia.org/wiki/Contraction_hierarchies), A-star in combination with arc flags and landmarks (Goldberg et al, see: [[1]](http://www.fabianfuchs.com/fabianfuchs_ALT.pdf), [[2]](https://ad-wiki.informatik.uni-freiburg.de/teaching/EfficientRoutePlanningSS2012)), etc

#### Expected results

Advanced routing algorithms

#### Knowledge prerequisite

Java and the ability to read and understand research papers

#### Skill Level

Medium-Hard

___
### Large, Random and Real-World Graph Generators

Add some additional graph generators which are commonly used in the graph world. 

   - Add faster generators for sparse graphs (see Vladimir Batagelj and Ulrik Brandes, “Efficient generation of large random networks”, Phys. Rev. E, 71, 036113, 2005). The library already contains several generators, but these ones are needed for very large graphs.
   - Implement the R-MAT generator for directed and undirected graphs (see Chakrabarti, Zhan and Faloutsos. "R-MAT: A Recursive Model for Graph Mining", Proceedings of the 2004 SIAM International Conference on Data Mining, 2004).
   - Implement the Chung-Lu generator which given an arbitrary degree sequence generates a random graph with the same expected degree sequence. See the following two papers for more details: http://www.math.ucsd.edu/~fan/wp/conn.pdf and http://aric.hagberg.org/papers/miller-2011-efficient.pdf.

#### Expected results

Additional graph generators.

#### Knowledge prerequisite

Java

#### Skill Level

Easy-Medium

___

### Coloring Algorithms

JGraphT contains a simple implementation of the backtracking algorithm of Brown. The project is to implement
improved exact coloring algorithms like the algorithm by Brélaz.
See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details.

#### Expected results

An exact backtracking coloring algorithm.

#### Knowledge prerequisite

Java

#### Skill Level

Medium-Hard
___
### Test graph invariants such as planarity, k-connected, etc.

JGraphT is currently missing code to test for various standard types of graphs such as planar, line, k-connected graphs.

   - Add an algorithm which tests for planarity of a graph. If the graph is planar, then provide a graph embedding. This algorithm may also provide a method to check whether the graph contains for instance a Kuratowski subgraph (not containing such a subgraph is a necessary condition for planarity). Add to the class `GraphTests` a boolean method `isPlanar`.
   - Add method `isLineGraph` to `GraphTests` class
   - Add a method to compute a line graph from a given graph and vice versa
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
### Parallel graph algorithms

Implementation of various classical, parallel algorithms for graphs. The goal of this project is to harness the power of multi-threaded CPUs. Examples of such algorithms are:
  - M. Luby, A Simple Parallel Algorithm for the Maximal Independent Set Problem

Some material wrt parallel computing, algorithms, common synchronization techniques etc can be found here: http://www-users.cs.umn.edu/~karypis/parbook/

#### Expected results

Additional algorithms which benefit from multiple threads. In addition, some experiments should be performed to assess how well the algorithm scales with respect to the number of threads.

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers. 

#### Skill Level

Medium-Hard

___
### Graph Drawing

As graph visualization is becoming more and more important, we would like to
include some basic support for [graph drawing](https://en.wikipedia.org/wiki/Graph_drawing) in the library.
We have recently started working on how to model the problem and adding basic graph drawing algorithms such as force directed graph drawing. 

The goal of this project is to enhance the support for graph drawing in the library.
A nice reference for graph drawing algorithms is the 
[Handbook of Graph Drawing and Visualization](http://cs.brown.edu/people/rtamassi/gdhandbook/chapters/force-directed.pdf).

#### Expected results

Addition of several graph drawing algorithms in the library.

#### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers.

#### Skill Level

Medium

___
### Local search algorithms

The goal of this project is to implement effient [local search](https://en.wikipedia.org/wiki/Local_search_%28optimization%29) algorithms for hard combinatorial optimization problems. Some of these algorithms are:

* Efficient approximate local search algorithm for the maximum cut problem in general graphs (weighted and unweighted)
* The iterated local search algorithm of Grosso, Locatelli, and Pullan for the maximum clique problem

#### Expected results

Fast and efficient heuristics for hard combinatorial optimization problems

#### Knowledge prerequisite

General background in combinatorial optimization, ability to read and understand graph algorithms from research papers.

#### Skill level

Medium

___
### Enhance support for network flows

* Implement the network simplex algorithm for minimum cost flow
* Implement the cost scaling algorithm for minimum cost flow
* Improve the existing capacity scaling successive shortest path algorithm (see Ravindra K. Ahuja, Thomas L. Magnantl. James B. Orlin. Network Flows. Chapter 10: repeated capacity scaling algorithm and enhanced capacity scaling algorithm)
* Check the performance improvement

#### Expected results

Faster algorithms for the minimum cost flow problem

#### Knowledge prerequisite

Linear programming and duality theory, ability to read and understand graph algorithms from research papers.

#### Skill level 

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
### Transitive Reduction

The library contains an implementation of transitive reduction which is quite old and needs to be refactored.

What needs to be done:

 * Remove the singleton pattern from the implementation. Follow the conventions used in more recent parts of the library, etc. and move the class to the connectivity package.
 * Read Hsu paper and refactor/rewrite/change the implementation in order to support all three cases which are (a) acyclic digraphs, (b) strongly connected digraphs, and (c) digraphs.
 * Enhance the library even further, by including algorithms for computing "minimum" reductions. Note that the algorithm by Hsu computes a "minimal" reduction. On the other hand, computing a "minimum" reduction is NP-Complete and therefore one has to read and implement some branch-and-bound algorithm and/or some approximation algorithm.

### Expected results

Refactored and enhanced support for transitive reduction.

### Knowledge prerequisite

Java & Ability to read and understand graph algorithms from research papers.

### Skill level 

Medium

___
### GraphBLAS Bindings

Recent research has identified the need for a set of common algebraic primitives on which graph algorithms can be recast in the language of sparse matrix linear algebra. The GraphBLAS API and its implementations tries to define such a set of primitives.

The project would be to provide Java bindings for the GraphBLAS API. 

See http://faculty.cse.tamu.edu/davis/GraphBLAS.html for GraphBLAS and https://github.com/bytedeco/javacpp-presets for examples of native libraries usage in the Java world.

### Expected results

Java bindings for the GraphBLAS API

### Knowledge prerequisite

Java, JNI and bindings generation.

### Skill level 

Medium
___
### Project `Open`
Aside from the previously stated projects, we welcoming additional graph-theoretical projects. Open projects will be evaluated based on their relevance, scope, applicability and user interest. Note that new (algorithmic) projects must be based on well-established algorithms, or accepted papers in respected academic journals. 

