This page contains project ideas for the GSoC 2020 program. As part of the efforts of adding highly optimized algorithms to the library, several projects are focused on implementing multithreaded and GPU-accelerated graph algorithms. We encourage students to look into these projects. 

The project's complexity varies depending on your background and skills. We encourage students to select the project they're most interested in. A possible choice is to propose your own project, see the last project for details. 

## Project ideas

### Support for multithreaded algorithms

The main objective of this project is to develop multithreaded algorithms such as parallel BFS, DFS, all-pairs shortest paths, parallel connected components, minimum spanning tree, Johnson algorithm, etc. This also includes developing efficient graph representation/synchronization to increase the speed-up. The list of algorithms is not complete, so you can include additional algorithms in your proposal. This project also includes testing the implementation on a multicore computer to confirm the speed-up compared with the sequential implementation.

Some material wrt parallel computing, algorithms, common synchronization techniques etc can be found here: http://www-users.cs.umn.edu/~karypis/parbook/

__Note:__ this project can be separated into several disjoint parts as long as every part is a complete project on its own

#### Expected result
Efficient multithreaded algorithms, necessary data structures and benchmark results for them

#### Knowledge prerequisite
Java multithreading

#### Skill level
Medium-Hard

----------

### Support for GPU-accelerated algorithms

The goal of this project to implement GPU-accelerated algorithms (BFS, single-source shortest path, all-pairs shortest paths, etc.) along with the necessary binding of the library to the GPU supporting packages (JCuda, etc.). The necessary part of this project is to test the performance of the implemented algorithms using modern GPUs and confirm the speed-up compared to the sequential versions.

Some useful information on the GPU-based graph algorithms can be found here:
* https://www.usenix.org/system/files/atc19-liu-hang.pdf
* https://arxiv.org/pdf/1701.01170.pdf

#### Expected result
A unified approach for developing GPU-based algorithms for JGraphT, implementation of the GPU-based algorithms and benchmark results for them

#### Knowledge prerequisite
Java and GPU computing

#### Skill level
Hard

----------

### Support for efficient multithreaded or GPU-based local search algorithms

In some cases, it's reasonable to search look for suboptimal solution of NP-complete problems using heuristic approaches. Due to the exponential size of the solution space, sequential implementations aren't the best choice for large graphs. The goal of this project is to implement efficient multithreaded local search algorithms. The main target is to achieve substantial speed-up compared to the sequential implementations. The possible algorithms options are:
* 2-opt or another type of heuristic for Traveling Salesman Problem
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

### Enhance support for network flows

At the moment, the library has a capacity scaling successive shortest path for minimum cost flow. This algorithm is not the fasted one in the area (see [this](https://github.com/jgrapht/jgrapht/pull/651#issuecomment-449967584) for comparison). The goal of this project is to implement __one__ alternative which will gain the highest speed-up. This project includes code benchmarks.

* The network simplex algorithm for minimum cost flow ([1], chapter 11)
* The cost scaling algorithm for minimum cost flow ([1], chapter 10, section 3)
* Improve the existing capacity scaling successive shortest path algorithm ([1], chapter 10, section 6)

[1] - Ravindra K. Ahuja, Thomas L. Magnantl. James B. Orlin. Network Flows.


#### Expected results

A faster algorithm for the minimum cost flow problem

#### Knowledge prerequisite

Linear programming and duality theory, ability to read and understand graph algorithms from research papers.

#### Skill level 

Medium/Hard

----------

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
Medium/Hard

-------- 

### Project `Open`
Aside from the previously stated projects, we welcoming additional graph-theoretical projects. Open projects will be evaluated based on their relevance, scope, applicability and user interest. Note that new (algorithmic) projects must be based on well-established algorithms, or accepted papers in respected academic journals. 

_____

## GSoC Mentors

__John Sichi (perfecthash@users.sourceforge.net)__ - JGraphT Project Administrator

__Joris Kinable ([profile](https://github.com/jkinable))__ - JGraphtT Project Reviewer/Committer and Release Manager

__Dimitrios Michail ([profile](https://github.com/d-michail))__ - JGraphT Project Reviewer/Committer

__Timofey Chudakov (timofey.chudakov@gmail.com | [profile](https://www.linkedin.com/in/timofey-chudakov-02626712a/))__ - Former GSoC Student, JGraphT Project Reviewer/Committer


