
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

### GML 
   - Add attributes support in GMLImporter (some work has already been done in PR #326 but
     has some issues which need to be resolved)

## Algorithms

### Shortest paths (org.jgrapht.alg.shortestpath)
   - Implement Johnson's algorithm for all-pairs shortest paths
   - Implement Bidirectional A* 
   - Add Eppstein's k-shortest paths algorithm
   - Add shortest path hierarchies

### Matchings (org.jgrapht.alg.matching)

  - Implement weighted version of Edmonds algorithm with blossoms (also includes perfect matchings). 
    We already have a version which is not weighted. The c++ graph library Lemon includes [implementations](http://lemon.cs.elte.hu/pub/doc/latest-svn/a00852.html) of this algorithm. It would be good to do a performance comparison.

### Simple cycles (org.jgrapht.alg.cycle)
   - Add interface which returns cycles as list of edges or a GraphPath
     and change the 4 algorithms to follow the interface.

### Colorings (org.jgrapht.experimental.alg.color)
   - Revise, refactor, and test Brown backtracking algorithm. Move stable version out of the experimental package.
   - Consider implementing the improved backtracking algorithm by Brélaz. See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details.

### Least Common Ancestors
   - Add proper interface, unify the different implementations and cleanup code.
   - Move to org.jgrapht.alg.lca package

### Hamiltonial Cycles
   - Revise Hamilton cycles algorithm (org.jgrapht.alg.HamiltonianCycle)
   - Improve the interface and the documentation
   - Test invariant for complete graph using GraphTests class

### Graph Generators (org.jgrapht.generate)
   - Add faster Gnp generator for sparse graphs (see Vladimir Batagelj and Ulrik Brandes, “Efficient generation of large random networks”, Phys. Rev. E, 71, 036113, 2005.)
   - Add graph generator based on the Barabási-Albert model

### Edge accessor
   - Create edge accessor interface and implementation (issue #298)
   - Refactor code all over the library which needs this pattern

### Graph indexes
   - Revise, refactor and cleanup graph indexes
   - Move them into separate package 

### Centrality Measures
   - Implement betweeness centrality (vertex and edge wise)

### K-cores
   - Implement k-cores algorithm from: Vladimir Batagelj, Matjaz Zaversnik: An O(m) Algorithm for Cores Decomposition of Networks.

### Graph square
   - Revise, refactor and test org.jgrapht.experimental.GraphSquare
   - Examine whether efficiency can be improved
   - If possible, move it out of experimental


