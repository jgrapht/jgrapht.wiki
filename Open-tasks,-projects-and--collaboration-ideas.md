
A detailed list of improvements/additions, that the JGraphT developers have already
identified, follows. The list is by no means exhaustive, feel free to enhance functionality in 
some other area and submit a pull-request.

## Demos
   - Write visualization demo of various algorithms in action. For example, the 
     ability to single-step a shortest-path traversal.
   - Write demo which transforms from DOT into GraphML
   - Write demo to execute shortest paths using A* and the ALT heuristic

## Documentation
   - Under 'User pages' write a page on how to use jgrapht is a new project. This includes some text on how to import the library into a new project through maven, or using the jar files. We should distinguish different IDEs (eclipse, intellij and netbeans)
   - Add structure to the pages under 'User Pages'. Currently it's a mess: an enumeration of unrelated topics. Feel free to introduce subcategories if that makes things better.
   - https://github.com/jgrapht/jgrapht/wiki/How-to-setup-your-development-environment-for-JGraphT, refers to older versions of the software (check and update to latest IDEs).
   - Update the demo code under 'User pages':
      - add a reference the test classes; they contain a lot of valuable examples.
      - Introduce some tutorial/documentation structure. Perhaps something like: https://graph-tool.skewed.de/static/doc/index.html.
      - It would be interesting to look for a possibility to inline code snippets. See this [project](See this project for details: https://github.com/BurdetteLamar/markdown_helper ) (note: first investigate how doable this is, or whether there are other alternative approaches). By inlining code from our repository, we don't have to manually update our Demo section. For inlining, check whether there is an easy way to do this.
      - Revise the demos. Make some clearly structured demos. Add demos on "Basic Graph Operations on Undirected Graphs", "Basic Graph Operations on Directed Graphs", "Importing a Graph from an External Format"
   - Include some new wiki pages on git commands which are useful for contributors. See e.g. https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request

## Importers/Exporters

### GraphML
Class [GraphMLImporter](https://github.com/jgrapht/jgrapht/blob/master/jgrapht-io/src/main/java/org/jgrapht/io/GraphMLImporter.java) supports GraphML version 1.0. Add subclasses for the following cases:
   - GraphML version 1.1
   - SVG extensions
   - yEd extensions (ygraphml)

### Pajek
See this [document](http://vlado.fmf.uni-lj.si/pub/networks/pajek/doc/draweps.htm) for the format's description.
   - Add Pajek exporter
   - Add Pajek importer, using antlr for the parser.

### XGMML
   - Add support for [XGMML](http://wiki.cytoscape.org/XGMML)

### Named graphs and Generators
   - Add named graphs. The result should be: `Graph<V,E> graph=NamedGraphs.PetersenGraph();` An overview of many named graphs can be found [here](http://doc.sagemath.org/html/en/reference/graphs/sage/graphs/graph_generators.html#sage.graphs.graph_generators.GraphGenerators.ButterflyGraph). Note that the sage implementation is open source, so we may be able to reuse their named graph definitions. More named graphs: http://mathworld.wolfram.com/TuttePolynomial.html
   - We are still missing a lot of [generators](https://networkx.github.io/documentation/latest/reference/generators.html)

## Adapters

### Mathematica Adapter
   - Add an adapter which enables mathematica and JGraphT using [Mathematica's Java interface](http://reference.wolfram.com/language/JLink/guide/JavaInterface.html). This can be similar to our Guava interface and should be done in a separate module.

### Matlab Adapter
   - Add an adapter which enables Matlab and JGraphT using [Matlabs's Java interface](https://www.mathworks.com/help/matlab/matlab-engine-api-for-java.html). This can be similar to our Guava interface and should be done in a separate module. Matlab has limited support for [graph theory objects](https://www.mathworks.com/help/symbolic/graph-theory-1.html).

## Algorithms

### Shortest paths (org.jgrapht.alg.shortestpath)
   - Implement Bidirectional A* 
   - Add Eppstein's k-shortest paths algorithm
   - Add shortest path contraction hierarchies and implement large scale routing algorithms

### Matchings (org.jgrapht.alg.matching)
  - Maximum Cardinality Matching in general graphs: Replace `EdmondsBlossomShrinking.java` which runs in O(N^4) by Micali and Vazirani's algorithm which runs in O(sqrt(N)*M). The algorithm can be found here:  Micali, Silvio; Vazirani, Vijay (1980). An O(V1/2E) algorithm for finding maximum matching in general graphs. 21st Annual Symposium on Foundations of Computer Science,. IEEE Computer Society Press, New York. pp. 17–27.
  - Algorithm for Maximum Weighted matchings in general weighted graphs
  - Algorithm for Max (or min) Weighted perfect matching in general weighted graphs. The current state-of-the-art algorithm can be found here: Kolmogorov, V. Blossom V: a new implementation of a minimum cost perfect matching algorithm. Math. Prog. Comp. (2009) 1: 43. doi:10.1007/s12532-009-0002-8

  - The c++ graph library Lemon includes [implementations](http://lemon.cs.elte.hu/pub/doc/latest-svn/a00852.html) of several of these algorithms. It would be good to do a performance comparison.

### Simple cycles (org.jgrapht.alg.cycle)
   - Add interface which returns cycles as list of edges or a GraphPath
     and change the 4 algorithms to follow the interface.

### Colorings (org.jgrapht.experimental.alg.color)
   - Revise, refactor, and test Brown backtracking algorithm. Move stable version out of the experimental package.
   - Consider implementing the improved backtracking algorithm by Brélaz. See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details.
   - Implement [edge coloring](https://en.wikipedia.org/wiki/Edge_coloring) algorithms.

### Least Common Ancestors
   - Add proper interface, unify the different implementations and cleanup code.
   - Move to org.jgrapht.alg.lca package

### Planarity
   - add an algorithm which tests for planarity of a graph. If the graph is planar, then provide a graph embedding. This algorithm may also provide a method to check whether the graph contains for instance a Kuratowski subgraph (not containing such a subgraph is a necessary condition for planarity)
   - add a method `GraphTests.isPlanar`

### Line graphs
   - add method isLineGraph to GraphTests class
   - add a method to compute a line graph from a given graph and vice versa

### Chordal graphs
   - Implement a method to compute a [minimal vertex separator](https://en.wikipedia.org/wiki/Chordal_graph#Minimal_separators) in a chordal graph. The paper Kumar, P. Madhavan, V. Minimal vertex separators of chordal graphs, 1998 could be a starting point.
   - Implement a WeakChordalityInspector. See http://www.cs.uoi.gr/~stavros/C-Papers/C-2004-SODA.pdf, http://doc.sagemath.org/html/en/reference/graphs/sage/graphs/weakly_chordal.html, http://www.ii.uib.no/~skeide/rec_wcg.pdf, https://webdocs.cs.ualberta.ca/~hayward/papers/iawcg.pdf. Wrt the last 2 references: the algorithms are a little bit more sophisticated and have own trade-offs. Both have O(m^2) running time complexity but different memory complexity - O(m^2) and O(n + m) respectively.
   - Implement minimum triangulation (http://www.ii.uib.no/~pinar/MCS-M.pdf). Use MCS and LexBFS for that.
   - Add a `StrongChordalityInspector` (and `GraphTests.isStronglyChordal` method). See https://en.wikipedia.org/wiki/Strongly_chordal_graph

### Cliques
Implement exact and heuristic methods to find the largest clique in a graph. A starting point would be [cliquer](https://users.aalto.fi/~pat/cliquer.html) and the well-known paper A fast algorithm for the maximum clique problem by Patrick Östergård. The new algorithms should be implemented in the `org.jgrapht.alg.clique` package and implement a new clique interface. This [PR](https://github.com/jgrapht/jgrapht/pull/249/files) could give some inspiration.

### graph connectivity
   - add method `GraphTests.isKConnected` to check whether a graph is k-connected
   - add algorithms to find the edge-connectivity and vertex connectivity of a graph. A good starting point is the paper "Computing Vertex Connectivity: New Bounds from Old Techniques" by Henzinger, Rao, Gabow, 2000

### Max flow
   - Implement Boykov-Kolmogorov max flow algorithm. See Vladimir Kolmogorov, “Graph Based Algorithms for Scene Reconstruction from Two or More Views”, PhD thesis, Cornell University, September 2003.and Yuri Boykov and Vladimir Kolmogorov, “An Experimental Comparison of Min-Cut/Max-Flow Algorithms for Energy Minimization in Vision”, IEEE Transactions on Pattern Analysis and Machine Intelligence, vol. 26, no. 9, pp. 1124-1137, Sept. 2004. DOI: [10.1109/TPAMI.2004.60](https://dx.doi.org/10.1109/TPAMI.2004.60)

### Graph Polynomials
Add algorithms to compute a number of well-known [graph polynomials](https://en.wikipedia.org/wiki/Graph_polynomial). For this we need a new data structure to store and represent polynomials. This data structure needs to be compatible with other algorithmic packages. Consider using [Apache commons math](http://commons.apache.org/proper/commons-math/userguide/overview.html) and in particular the classes [PolynomialFunction](http://commons.apache.org/proper/commons-math/javadocs/api-3.6.1/org/apache/commons/math3/analysis/polynomials/PolynomialFunction.html). Need to check whether a Multivariate version of the PolynomialFunction exists.
   - Tutte Polynomial: https://en.wikipedia.org/wiki/Tutte_polynomial and Computing Tutte Polynomials. Gary Haggard, David J. Pearce and Gordon Royle. In ACM Transactions on Mathematical Software, Volume 37(3), article 24, 2010. Preprint: http://homepages.ecs.vuw.ac.nz/~djp/files/TOMS10.pdf
   - Chromatic Polynomial: http://mathworld.wolfram.com/ChromaticPolynomial.html. Birkhoff and Lewis, Chromatic Polynomials, Trans. AMS, Vol. 60, p.355–451, 1946.
   - Flow Polynomial: http://mathworld.wolfram.com/FlowPolynomial.html
   - Rank Polynomial: http://mathworld.wolfram.com/RankPolynomial.html
   - Reliability Polynomial: http://mathworld.wolfram.com/ReliabilityPolynomial.html

### Graph Tests
Several graph tests are still missing, including, but not limited to:
   - `GraphTests.isPerfect`, `GraphTests.isWeaklyPerfect`, `GraphTests.isStronglyPerfect`. See http://mathworld.wolfram.com/PerfectGraph.html 
   - `GraphTests.isMedian`. See https://en.wikipedia.org/wiki/Median_graph
   - `GraphTests.isPlanar` (see planarity topic above)
   - `GraphTests.isOuterPlanar` See https://en.wikipedia.org/wiki/Planar_graph#Outerplanar_graphs
   - `GraphTests.isMaximalPlanar` See https://en.wikipedia.org/wiki/Planar_graph#Maximal_planar_graphs. A maximal planar graph is sometimes also called a Triangulated Graph (http://mathworld.wolfram.com/TriangulatedGraph.html), so perhaps a isTriangulated method would make sense. Notice that the term 'triangulated' also occurs in the context of chords. It needs to be verified (and clarified) what the relation is, to avoid any sort of confusion (see note number 2 in this wiki article https://en.wikipedia.org/wiki/Chordal_graph). 
   - `GraphTests.isKConnected` (see connectivity topic above)
   - `GraphTests.isLineGraph` (see line graph topic above)
   - `GraphTests.isBergeGraph` See http://mathworld.wolfram.com/BergeGraph.html. Clarify the difference between `GraphTests.isWeaklyChordal` and `GraphTests.isBerge`. For the implementation, see the paper Recognizing Berge Graphs" (2003) by Chudnovsky, Cornuejols, Liu, Seymour and Vuskovic and the abandoned [PR #193](https://github.com/jgrapht/jgrapht/pull/193)
   - `GraphTests.isChordlessGraph`see http://mathworld.wolfram.com/ChordlessGraph.html. Related to this are algorithms which detect chordless cycles in the graph.

### Vertex Cover
   - Refactor `org.jgrapht.alg.VertexCoverTest`. Structure should be similar to `MaximumFlowAlgorithmTest` with an `abstract VertexCoverAlgorithm<V> createSolver()` method.