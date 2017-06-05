
A detailed list of improvements/additions, that the JGraphT developers have already
identified, follows. The list is by no means exhaustive, feel free to enhance functionality in 
some other area and submit a pull-request.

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

### Pajek
See this [document](http://vlado.fmf.uni-lj.si/pub/networks/pajek/doc/draweps.htm) for the format's description.
   - Add Pajek exporter
   - Add Pajek importer, using antlr for the parser.

### XGMML
   - Add support for [XGMML](http://cgi5.cs.rpi.edu/research/groups/pb/punin/public_html/XGMML)

### Named graphs
   - Add named graphs. The result should be: `Graph<V,E> graph=NamedGraphs.PetersenGraph();` An overview of many named graphs can be found here: [sage](http://doc.sagemath.org/html/en/reference/graphs/sage/graphs/graph_generators.html#sage.graphs.graph_generators.GraphGenerators.ButterflyGraph). Note that the sage implementation is open source, so we may be able to reuse their named graph definitions.

## Algorithms

### Shortest paths (org.jgrapht.alg.shortestpath)
   - Implement Bidirectional A* 
   - Add Eppstein's k-shortest paths algorithm
   - Add shortest path hierarchies

### Matchings (org.jgrapht.alg.matching)
  - Maximum Cardinality Matching in general graphs: Replace `EdmondsBlossomShrinking.java` which runs in O(N^4) by Micali and Vazirani's algorithm which runs in O(sqrt(N)*M). The algorithm can be found here:  Micali, Silvio; Vazirani, Vijay (1980). An O(V1/2E) algorithm for finding maximum matching in general graphs. 21st Annual Symposium on Foundations of Computer Science,. IEEE Computer Society Press, New York. pp. 17–27.
  - Algorithm for Maximum Weighted matchings in general weighted graphs
  - Algorithm for Max (or min) Weighted perfect matching in general weighted graphs. The current state-of-the-art algorithm can be found here: Kolmogorov, V. Blossom V: a new implementation of a minimum cost perfect matching algorithm. Math. Prog. Comp. (2009) 1: 43. doi:10.1007/s12532-009-0002-8

  - The c++ graph library Lemon includes [implementations](http://lemon.cs.elte.hu/pub/doc/latest-svn/a00852.html) of several of these algorithms. It would be good to do a performance comparison.

### Simple cycles (org.jgrapht.alg.cycle)
   - Add interface which returns cycles as list of edges or a GraphPath
     and change the 4 algorithms to follow the interface.
   - Add algorithm to compute the girth of a graph. In undirected graphs, the girth is the length of the shortest cycle or INF if the graph has no cycle. In digraphs, the girth is the length of the shortest directed cycle. For a O(nm) algorithm, see http://webcourse.cs.technion.ac.il/234247/Winter2003-2004/ho/WCFiles/Girth.pdf. For an algorithm with an average n^2 runtime complexity, see Itai, A. Rodeh, M. Finding a minimum circuit in a graph.

### Colorings (org.jgrapht.experimental.alg.color)
   - Revise, refactor, and test Brown backtracking algorithm. Move stable version out of the experimental package.
   - Consider implementing the improved backtracking algorithm by Brélaz. See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details.

### Least Common Ancestors
   - Add proper interface, unify the different implementations and cleanup code.
   - Move to org.jgrapht.alg.lca package

### Graph Generators (org.jgrapht.generate)
   - Add faster Gnp generator for sparse graphs (see Vladimir Batagelj and Ulrik Brandes, “Efficient generation of large random networks”, Phys. Rev. E, 71, 036113, 2005.)

### Graph indexes
   - Revise, refactor and cleanup graph indexes
   - Move them into separate package 

### Centrality Measures
   - Implement betweeness centrality (vertex and edge wise)

### Planarity
   - add an algorithm which tests for planarity of a graph. If the graph is planar, then provide a graph embedding. This algorithm may also provide a method to check whether the graph contains for instance a Kuratowski subgraph (not containing such a subgraph is a necessary condition for planarity)
   - add to the class GraphTests a boolean method isPlanar

### Line graphs
   - add method isLineGraph to GraphTests class
   - add a method to compute a line graph from a given graph and vice versa

### Chordal graphs
   - add to the class GraphTests a boolean method isChordal

### graph connectivity
   - add method to `GraphTests` to check whether a graph is k-connected
   - add algorithms to find the edge-connectivity and vertex connectivity of a graph. A good starting point is the paper "Computing Vertex Connectivity: New Bounds from Old Techniques" by Henzinger, Rao, Gabow, 2000