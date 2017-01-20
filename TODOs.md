
A detailed list of improvements/additions, that the JGraphT developers have already
identified, follows. The list is by no means exhaustive, feel free to enhance functionality in 
some other area and submit a pull-request.

## Algorithms

### Shortest paths
   - Implement Johnson's algorithm for all-pairs shortest paths
   - Implement Bidirectional A* 
   - Add Eppstein's k-shortest paths algorithm
   - Add shortest path hierarchies

### Matchings (package org.jgrapht.alg.matching)

  - Implement weighted version of Edmonds algorithm with blossoms. 
    We already have a version which is not weighted.

### Simple cycles (package org.jgrapht.alg.cycle)
   - Add interface which returns cycles as list of edges or a GraphPath
     and change the 4 algorithms to follow the interface.

### Colorings (package org.jgrapht.experimental.alg.color)
   - Add proper interface for coloring algorithm
   - Revise, refactor and test greedy coloring
   - Revise, refactor and test Brown backtracking algorithm
   - Move stable versions out of the experimental package
   - See the following [document](https://www.google.gr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=7&ved=0ahUKEwiF9J2HndDRAhWsNpoKHeedBRMQFggtMAY&url=https%3A%2F%2Fwww.mathematik.tu-clausthal.de%2Ffileadmin%2FAG-GraphentheorieKombinatorik%2Fpapers%2Fgca.ps&usg=AFQjCNFJjiuv1ZZsMo3V-ptpaJ_WtOtbyA&bvm=bv.144224172,d.bGs&cad=rja) for algorithmic details

### Least Common Ancestors
   - Add proper interface and unify the different implementations
   - Cleanup code
   - Move to org.jgrapht.alg.lca package

### Hamiltonial Cycles
   - Revise Hamilton cycles algorithm (org.jgrapht.alg.HamiltonianCycle)
   - Improve the interface
   - Improve the documentation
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
   - Implement closeness centrality computation
   - Implement betweeness centrality (vertex and edge wise)

### K-cores
   - Implement k-cores algorithm from: Vladimir Batagelj, Matjaz Zaversnik: An O(m) Algorithm for Cores Decomposition of Networks.

### Graph square
   - Revise, refactor and test org.jgrapht.experimental.GraphSquare
   - Examine whether efficiency can be improved
   - If possible, move it out of experimental

## Importers/Exporters

### GraphML
   - support GraphML version 1.1
   - support SVG extensions
   - support yEd extensions (ygraphml)

### Pajek
   - Add Pajek exporter
   - Add Pajek importer

### GML 
   - Add attributes support in GMLImporter (some work has already been done in PR #326 but
     has some issues which need to be resolved)

## Packaging and Build System
   - Split ext submodule into ext and io submodule.
   - Move perf classes into jgrapht-benchmarks submodule

## Demos
   - Write visualization demo of various algorithms in action. For example, the 
     ability to single-step a shortest-path traversal.
   - Write demo which transforms from DOT into GraphML
   - Write demo to execute shortest paths using A* and the ALT heuristic

