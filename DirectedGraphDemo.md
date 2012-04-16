	/* DirectedGraphDemo.java --- demonstration of operations on directed graphs
	 * Copyright (C) 2008  Minh Van Nguyen &lt;nguyenminh2@gmail.com&gt;
	 *
	 * This program is free software; you can redistribute it and/or  modify
	 * it under the terms of the GNU General Public License as published  by
	 * the Free Software Foundation; either version 2 of the License, or
	 * (at your option) any later version.
	 *
	 * This program is distributed in the hope that it will be useful,
	 * but WITHOUT ANY WARRANTY; without even the implied warranty of
	 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
	 * GNU General Public License for more details.
	 *
	 * You should have received a copy of the GNU General Public License
	 * along with this program; if not, write to the Free Software
	 * Foundation, Inc., 59 Temple Place - Suite 330, Boston, MA 02111-1307, USA.
	 */

	import java.util.List;
	import org.jgrapht.alg.*;
	import org.jgrapht.*;
	import org.jgrapht.graph.*;

	/**
	 * This class demonstrates some of the operations that can be performed on
	 * directed graphs. After constructing a basic directed graph, it computes all
	 * the strongly connected components of this graph. It then finds the shortest
	 * path from one vertex to another using Dijkstra's shortest path algorithm.
	 * The sample code should help to clarify to users of JGraphT that the class
	 * org.jgrapht.alg.DijkstraShortestPath can be used to find shortest paths
	 * within directed graphs.
	 *
	 * @author Minh Van Nguyen
	 * @since 2008-01-17
	 */
	public class DirectedGraphDemo {
	    public static void main(String args[]) {
	        // constructs a directed graph with the specified vertices and edges
	        DirectedGraph&lt;String, DefaultEdge&gt; directedGraph =
	            new DefaultDirectedGraph&lt;String, DefaultEdge&gt;
	            (DefaultEdge.class);
	        directedGraph.addVertex(&quot;a&quot;);
	        directedGraph.addVertex(&quot;b&quot;);
	        directedGraph.addVertex(&quot;c&quot;);
	        directedGraph.addVertex(&quot;d&quot;);
	        directedGraph.addVertex(&quot;e&quot;);
	        directedGraph.addVertex(&quot;f&quot;);
	        directedGraph.addVertex(&quot;g&quot;);
	        directedGraph.addVertex(&quot;h&quot;);
	        directedGraph.addVertex(&quot;i&quot;);
	        directedGraph.addEdge(&quot;a&quot;, &quot;b&quot;);
	        directedGraph.addEdge(&quot;b&quot;, &quot;d&quot;);
	        directedGraph.addEdge(&quot;d&quot;, &quot;c&quot;);
	        directedGraph.addEdge(&quot;c&quot;, &quot;a&quot;);
	        directedGraph.addEdge(&quot;e&quot;, &quot;d&quot;);
	        directedGraph.addEdge(&quot;e&quot;, &quot;f&quot;);
	        directedGraph.addEdge(&quot;f&quot;, &quot;g&quot;);
	        directedGraph.addEdge(&quot;g&quot;, &quot;e&quot;);
	        directedGraph.addEdge(&quot;h&quot;, &quot;e&quot;);
	        directedGraph.addEdge(&quot;i&quot;, &quot;h&quot;);

	        // computes all the strongly connected components of the directed graph
	        StrongConnectivityInspector sci =
	            new StrongConnectivityInspector(directedGraph);
	        List stronglyConnectedSubgraphs = sci.stronglyConnectedSubgraphs();

	        // prints the strongly connected components
	        System.out.println(&quot;Strongly connected components:&quot;);
	        for (int i = 0; i &lt; stronglyConnectedSubgraphs.size(); i++) {
	            System.out.println(stronglyConnectedSubgraphs.get(i));
	        }
	        System.out.println();

	        // Prints the shortest path from vertex i to vertex c. This certainly
	        // exists for our particular directed graph.
	        System.out.println(&quot;Shortest path from i to c:&quot;);
	        List path =
	            DijkstraShortestPath.findPathBetween(directedGraph, &quot;i&quot;, &quot;c&quot;);
	        System.out.println(path + &quot;\n&quot;);

	        // Prints the shortest path from vertex c to vertex i. This path does
	        // NOT exist for our particular directed graph. Hence the path is
	        // empty and the variable &quot;path&quot; must be null.
	        System.out.println(&quot;Shortest path from c to i:&quot;);
	        path = DijkstraShortestPath.findPathBetween(directedGraph, &quot;c&quot;, &quot;i&quot;);
	        System.out.println(path);
	    }
	}