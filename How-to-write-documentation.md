## Javadoc
All classes and methods should be properly documented. The javadoc at the beginning of a class should specifically mention:

- First line is a short summary of the class, e.g. "Floyd-Warshall all-pairs shortest path algorithm".
- Next lines/paragraphs define the concep, e.g. "A shortest-path in a graph is ..."
- Next lines/paragraphs describe the class, e.g. a description of what the algorithm does.

In case the class implements an algorithm, the Javadoc must mention:
- the runtime complexity of the algorithm.
- the source (academic paper/book) which first described the algorithm.
- the books/papers/websites you used to create this specific implementation.

Partial Example:
> ...This implementation of Edmond's algorithm has a runtime complexity of O(m alpha(m,n)). Edmonds' original algorithm first appeared in Edmonds, J. Paths, trees, and flowers. Canadian Journal of Mathematics 17, 1965, pp. 449-467. This implementation however follows more closely the description provided in Tarjan, R.E. Data Structures and Network Algorithms. Society for Industrial and Applied Mathematics, 1983, chapter 9. In addition, the following sources were used for the implementation:

## Inline comments ##
It is important that you document long sequences of code and private functions. This enables other developers to understand your implementation, to extend your code with additional functionality, or to simply find and fix bugs.

## Math in Javadoc ##
Math (functions/equations/...) can be incorporated in jgrapht's javadoc using latex. Mathjax is used to automatically render the equations. 

Math is included in javadoc in the same was as you would write math in latex documents. To write inline math, wrap equations in `$` signs. E.g. this `$4+3$` is an inline equation. To write larger blocks of math, wrap the equations in brackets: `\[ 4+3 \]`.

For more details on math functionality in latex, see [Latex math](https://en.wikibooks.org/wiki/LaTeX/Mathematics) and [Latex advanced math](https://en.wikibooks.org/wiki/LaTeX/Advanced_Mathematics).

Here is a complete example:
```
/**
 * Compute the <a href="http://mathworld.wolfram.com/GraphEccentricity.html">eccentricity</a> of
 * each vertex in the graph. The eccentricity of a vertex $u$ is defined as $\max_{v}d(u,v)$,
 * where $d(u,v)$ is the shortest path between vertices $u$ and $v$. If the graph is
 * disconnected, the eccentricity of each vertex is {@link Double#POSITIVE_INFINITY}. The
 * runtime complexity of this method is $O(n^2+L)$, where $L$ is the runtime complexity of the
 * shortest path algorithm provided during construction of this class.
 *
 * @return a map containing the eccentricity of each vertex.
 */
```

Notes:

- if you get an error `--allow-script-in-comments` while trying to build Javadoc, upgrade your JDK to Java 8 u121 or later.
- When building javadoc, it may happen that you get the error: `not valid html`. This happens for instance when you try to compile the following (valid) javadoc:
`/** My javadoc \[\begin{align} 4+5 & 6+7 \end{align}\] */`
Although correct, the javadoc parser doesn't recognize the math block. In this case, the error is thrown because of the `&` sign. Replacing `&` by the html encoding `&amp;` solves the issue.