This page contains project ideas for the GSoC 2020 program. As part of the efforts of adding highly optimized algorithms to the library, several projects are focused on implementing multithreaded and GPU-accelerated graph algorithms. We encourage students to look into these projects.

## Project ideas

### Support for multithreaded algorithms

The main objective of this project is to develop multithreaded algorithms such as parallel BFS, DFS, all-pairs shortest paths, parallel connected components, minimum spanning tree, Johnson algorithm, etc. This also includes developing efficient graph representation/synchronization to increase the speed-up. The list of algorithms is not complete, so you can include additional algorithms in your proposal. This project also includes testing the implementation on a multicore computer to confirm the speed-up compared with the sequential implementation.

Some material wrt parallel computing, algorithms, common synchronization techniques etc can be found here: http://www-users.cs.umn.edu/~karypis/parbook/

___Note:___ this project can be separated into several disjoint parts as long as every part is a complete project on its own

#### Expected result
Efficient multithreaded algorithms, necessary data structures and benchmark results for them

#### Knowledge prerequisite
Java multithreading

#### Skill level
Medium-Hard

----------

### Support for GPU-accelerated algorithms

The goal of this project to implement GPU-accelerated algorithms (BFS, single-source shortest path, all-pairs shortest paths, etc.) along with the necessary binding of the library to the GPU supporting packages (JCuda, etc.). The necessary part of this project is to test the performance of the implemented algorithms using modern GPUs and confirm the spead-up compared to the sequential versions.

#### Expected result
A unified approach for developing GPU-based algorithms for JGraphT, implementation of the GPU-based algorithms and benchmark results for them

#### Knowledge prerequisite
Java and GPU computing

#### Skill level
Hard

----------

### Support for efficient multithreaded or GPU-based local search algorithms

The goal is to implement efficient multithreaded local search algorithms. The main target is to achieve substantial speed-up compared to the sequential implementations. The possible algorithms options are:
* 2-opt or other type of heuristic for Traveling Salesman Problem
* Local search algorithm for {maximum independent set}/{maximum clique} problem. The problem variant might be weighted.
This project includes code benchmarks to confirm speed-up

__Note:__ you're welcome to suggest your own algorithm option

#### Expected result
Efficient implementation of the local search algorithm for combinatorial optimization problems with benchmark results

#### Knowledge prerequisite
Java and {multithreading or GPU computing}

----------

### GraphBLAS Bindings

Recent research has identified the need for a set of common algebraic primitives on which graph algorithms can be recast in the language of sparse matrix linear algebra. The GraphBLAS API and its implementations tries to define such a set of primitives.

The project would be to provide Java bindings for the GraphBLAS API. 

See http://faculty.cse.tamu.edu/davis/GraphBLAS.html for GraphBLAS and https://github.com/bytedeco/javacpp-presets for examples of native libraries usage in the Java world.

#### Expected results

Java bindings for the GraphBLAS API

#### Knowledge prerequisite

Java, JNI and bindings generation.

#### Skill level 

Medium

----------

## Regular project ideas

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