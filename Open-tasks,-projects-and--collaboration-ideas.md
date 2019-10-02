
A detailed list of improvements/additions, that the JGraphT developers have already
identified, follows. The list is by no means exhaustive, feel free to enhance functionality in 
some other area and submit a pull-request.

## Wiki
   - Create/generate a custom side bar for our wiki. Something like this would be nice: https://raw.githubusercontent.com/wiki/adriantanasa/github-wiki-sidebar/images/github-wiki-sidebar-generator.png

## Demos
   - Write visualization demo of various algorithms in action. For example, the 
     ability to single-step a shortest-path traversal.
   - Write demo which transforms from DOT into GraphML
   - Write demo to execute shortest paths using A* and the ALT heuristic

## Importers/Exporters

### GraphML
Class [GraphMLImporter](https://github.com/jgrapht/jgrapht/blob/master/jgrapht-io/src/main/java/org/jgrapht/io/GraphMLImporter.java) supports GraphML version 1.0. Add subclasses for the following cases:
   - GraphML version 1.1
   - SVG extensions
   - yEd extensions (ygraphml)

### Matrix Market Exchange Format

See this [document](https://people.sc.fsu.edu/~jburkardt/data/mm/mm.html) for the format.

### Pajek
See this [document](http://vlado.fmf.uni-lj.si/pub/networks/pajek/doc/draweps.htm) for the format's description.
   - Add Pajek exporter
   - Add Pajek importer, using antlr for the parser.

### XGMML
   - Add support for [XGMML](http://wiki.cytoscape.org/XGMML)

### Named graphs and Generators
   - We are still missing a lot of [generators](https://networkx.github.io/documentation/latest/reference/generators.html)

## Adapters

### Mathematica Adapter
   - Add an adapter which enables mathematica and JGraphT using [Mathematica's Java interface](http://reference.wolfram.com/language/JLink/guide/JavaInterface.html). This can be similar to our Guava interface and should be done in a separate module.

### Matlab Adapter
   - Add an adapter which enables Matlab and JGraphT using [Matlabs's Java interface](https://www.mathworks.com/help/matlab/matlab-engine-api-for-java.html). This can be similar to our Guava interface and should be done in a separate module. Matlab has limited support for [graph theory objects](https://www.mathworks.com/help/symbolic/graph-theory-1.html).

## Algorithms

### Shortest paths (org.jgrapht.alg.shortestpath)
   - Implement Bidirectional A* (PR has been submitted)
   - Add Eppstein's k-shortest paths algorithm (PR has been submitted)
   - Add Yen's shortest path algorithm (abandoned PR exists)
   - Add shortest path contraction hierarchies and implement large scale routing algorithms

### Simple cycles (org.jgrapht.alg.cycle)
   - Add interface which returns cycles as list of edges or a GraphPath
     and change the 4 algorithms to follow the interface.

### Minimum mean cycle
   - Add an efficient algorithm for finding minimum mean cycle in the directed weighted graph. Consider implementing one of the following algorithms: Karp's original algorithm, Hartman-Orlin algorithm or Howard's algorithm for minimum mean cycle.

### Colorings (org.jgrapht.experimental.alg.color)
   - Consider implementing the improved backtracking algorithm by Brélaz. See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details.
   - Implement [edge coloring](https://en.wikipedia.org/wiki/Edge_coloring) algorithms.

### Planarity
   - add an algorithm which tests for planarity of a graph. If the graph is planar, then provide a graph embedding. This algorithm may also provide a method to check whether the graph contains for instance a Kuratowski subgraph (not containing such a subgraph is a necessary condition for planarity)
   - add a method `GraphTests.isPlanar`

### Line graphs
   - add method isLineGraph to GraphTests class

### Chordal graphs
   - Implement a method to compute a [minimal vertex separator](https://en.wikipedia.org/wiki/Chordal_graph#Minimal_separators) in a chordal graph. The paper Kumar, P. Madhavan, V. Minimal vertex separators of chordal graphs, 1998 could be a starting point.
   - Implement minimum triangulation (http://www.ii.uib.no/~pinar/MCS-M.pdf). Use MCS and LexBFS for that.
   - Add a `StrongChordalityInspector` (and `GraphTests.isStronglyChordal` method). See https://en.wikipedia.org/wiki/Strongly_chordal_graph

### Interval graphs
   - Implement detection algorithm which tests whether a graph is an interval graph or a comparability graph. This [paper](https://doi.org/10.1016/S0304-3975(97)00241-7) might be a good starting point (check for more recent works!). The algorithm must provide a proof if the graph is or isn't an interval graph. Interval graphs have a perfect elimination order. Similar to `ChordalGraphColoring`, the class should implement a `getPerfectEliminationOrder()` method.


### Cliques
Implement exact and heuristic methods to find the largest clique in a graph. A starting point would be [cliquer](https://users.aalto.fi/~pat/cliquer.html) and the well-known paper A fast algorithm for the maximum clique problem by Patrick Östergård. The new algorithms should be implemented in the `org.jgrapht.alg.clique` package and implement a new clique interface. This [PR](https://github.com/jgrapht/jgrapht/pull/249/files) could give some inspiration.

### Graph Isomorphism
   - Add fast algorithms to test graph isomorphisms. Nauty, by Brendan D. McKay might be a good starting point. Old reference: [Efficient Algorithms for Graph Isomorphism Testing Jose Luis Lopez Presa PhD thesis (2009)](https://www.etsist.upm.es/uploaded/docs_personales/lopez_presa_jose_luis/tesis/thesis.pdf)

### Graph connectivity
   - add method `GraphTests.isKConnected` to check whether a graph is k-connected
   - add algorithms to find the edge-connectivity and vertex connectivity of a graph. A good starting point is the paper "Computing Vertex Connectivity: New Bounds from Old Techniques" by Henzinger, Rao, Gabow, 2000

### Dynamic connectivity
   - add support for the [incremental connectivity](https://en.wikipedia.org/wiki/Dynamic_connectivity#Incremental_connectivity)
   - add support for the [decremental connectivity](https://en.wikipedia.org/wiki/Dynamic_connectivity#Decremental_connectivity) for acyclic and general graphs
   - add support for the [fully dymamic connectivity](https://en.wikipedia.org/wiki/Dynamic_connectivity#Fully_dynamic_connectivity) for acyclic and general graphs
   - attempt to unify these algorithms with a common interface

### Max flow
   - Implement Boykov-Kolmogorov max flow algorithm. See Vladimir Kolmogorov, “Graph Based Algorithms for Scene Reconstruction from Two or More Views”, PhD thesis, Cornell University, September 2003.and Yuri Boykov and Vladimir Kolmogorov, “An Experimental Comparison of Min-Cut/Max-Flow Algorithms for Energy Minimization in Vision”, IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 26, no. 9, pp. 1124-1137, Sept. 2004. DOI: [10.1109/TPAMI.2004.60](https://dx.doi.org/10.1109/TPAMI.2004.60)

### Graph Polynomials
Add algorithms to compute a number of well-known [graph polynomials](https://en.wikipedia.org/wiki/Graph_polynomial). For this we need a new data structure to store and represent polynomials. This data structure needs to be compatible with other algorithmic packages. Consider using [Apache commons math](http://commons.apache.org/proper/commons-math/userguide/overview.html) and in particular the classes [PolynomialFunction](http://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/analysis/polynomials/PolynomialFunction.html). Need to check whether a Multivariate version of the PolynomialFunction exists.
   - Tutte Polynomial: https://en.wikipedia.org/wiki/Tutte_polynomial and Computing Tutte Polynomials. Gary Haggard, David J. Pearce and Gordon Royle. In ACM Transactions on Mathematical Software, Volume 37(3), article 24, 2010. Preprint: http://homepages.ecs.vuw.ac.nz/~djp/files/TOMS10.pdf
   - Chromatic Polynomial: http://mathworld.wolfram.com/ChromaticPolynomial.html. Birkhoff and Lewis, Chromatic Polynomials, Trans. AMS, Vol. 60, p.355–451, 1946.
   - Flow Polynomial: http://mathworld.wolfram.com/FlowPolynomial.html
   - Rank Polynomial: http://mathworld.wolfram.com/RankPolynomial.html
   - Reliability Polynomial: http://mathworld.wolfram.com/ReliabilityPolynomial.html

### Measures
   - Implement an algorithm to compute the [bandwidth](https://en.wikipedia.org/wiki/Graph_bandwidth) of a graph. Add a static method to `GraphMeasurer`.
   - Implement an algorithm to compute the [pathwidth](https://en.wikipedia.org/wiki/Pathwidth) of a graph. Add a static method to `GraphMeasurer`. This also requires to implement a path decomposition (add implementation to decomposition package).

### Community detection
   - Implement [Louvain Modularity](https://en.wikipedia.org/wiki/Louvain_Modularity)
   - Implement the [Girvan–Newman algorithm](https://en.wikipedia.org/wiki/Girvan%E2%80%93Newman_algorithm)
   - Consider adding alternative community detection algorithms: https://en.wikipedia.org/wiki/Community_structure

### Decompositions
   - Implement [Modular Decomposition](https://en.wikipedia.org/wiki/Modular_decomposition)

### Trees
   - Implement Lengauer-Tarjan dominator tree algorithm:  Thomas Lengauer and Robert Endre Tarjan: A fast algorithm for finding dominators in a flowgraph, ACM Transactions on Programming Language and Systems, 1(1):121-141, 1979.

### Graph Tests
Several graph tests are still missing, including, but not limited to:
   - `GraphTests.isPerfect`, `GraphTests.isWeaklyPerfect`, `GraphTests.isStronglyPerfect`. See http://mathworld.wolfram.com/PerfectGraph.html 
   - `GraphTests.isMedian`. See https://en.wikipedia.org/wiki/Median_graph
   - `GraphTests.isPlanar` (see planarity topic above)
   - `GraphTests.isOuterPlanar` See https://en.wikipedia.org/wiki/Planar_graph#Outerplanar_graphs
   - `GraphTests.isMaximalPlanar` See https://en.wikipedia.org/wiki/Planar_graph#Maximal_planar_graphs. A maximal planar graph is sometimes also called a Triangulated Graph (http://mathworld.wolfram.com/TriangulatedGraph.html), so perhaps a isTriangulated method would make sense. Notice that the term 'triangulated' also occurs in the context of chords. It needs to be verified (and clarified) what the relation is, to avoid any sort of confusion (see note number 2 in this wiki article https://en.wikipedia.org/wiki/Chordal_graph). 
   - `GraphTests.isKConnected` (see connectivity topic above)
   - `GraphTests.isLineGraph` (see line graph topic above)
   - `GraphTests.isChordlessGraph`see http://mathworld.wolfram.com/ChordlessGraph.html. Related to this are algorithms which detect chordless cycles in the graph.
