When adding new functionality to JGraphT (or documenting existing functionality), a good way to help users understand it is to write tutorial pages which include example code.  We've developed some [[infrastructure|Website-Deployment#markdown-expansion]] which supports this effort.  Here's how to use it:

1. Develop your example code as a [[runnable example|Running-JGraphT-demos]] under the [jgrapht-demo](https://github.com/jgrapht/jgrapht/tree/master/jgrapht-demo/src/main/java/org/jgrapht/demo) module.
1. Add comments (using the directive convention explained in [the section below](#comment-directive-convention)) to delimit the portions of code that you want to be able to include in your tutorial pages.  See [LabeledEdges.java](https://github.com/jgrapht/jgrapht/blob/master/jgrapht-demo/src/main/java/org/jgrapht/demo/LabeledEdges.java) for an example.
1. Write your tutorial pages as markdown templates in the [guide-templates](https://github.com/jgrapht/jgrapht/tree/master/docs/guide-templates) subdirectory of the docs tree.  See [LabeledEdges.md](https://github.com/jgrapht/jgrapht/tree/master/docs/guide-templates/LabeledEdges.md) for an example.
1. Link to your tutorial pages from [the UserGuide index](https://github.com/jgrapht/jgrapht/blob/master/docs/guide/UserGuide.md).  Note that if your template page is named MyExample.md, then the generated result will be EX-MyExample.md, and your link should reference the generated result, not the template.  Just follow one of the existing examples and everything should come out peachy.
1. Push your changes up to github (you should be doing your development in a branch in your clone of JGraphT).
1. Perform a [[local docs deployment|Website-Deployment#local-testing]] to preview your tutorial pages and make sure they look the way you want.  Take a look at [this expanded template](https://jgrapht.org/guide/EX-LabeledEdges) for an example of what you should see.
1. Submit a pull request which combines your example code with your tutorial pages; we'll review it and merge it once any issues have been resolved.  This pull request must adhere to all of our [[guidelines|Contributor-Guidelines]], with the exception that example code does not need to be accompanied by a unit test.
1. After the pull request gets merged successfully, the JGraphT website will be updated automatically within fifteen minutes or so by our automated deployment system.

By following this route, you'll increase the likelihood that your tutorial page will continue to be relevant even as the JGraphT codebase evolves.  Why?  Because future commits will have to keep all demo code compiling cleanly, so when contributing changes which break your example, developers will be required to update your example (and possibly tutorial page) as well.

The deprecated alternative is to write a wiki page which includes a static code block.  This was the approach we used in the past; over time, the examples decomposed into a pile of broken code.  For this reason, we prefer that contributors follow the new approach instead.

Note that when developing example code which accompanies new functional code, it's usually a good idea to do it in a separate pull request from the functional code.  This allows us to complete the review for the functional code and get it merged before moving on to reviewing the example code.

## Comment Directive Convention

To delimit portions of example code to be referenced by your tutorial pages, use the convention

    //@example:section-name:begin
    ...Java code to be extracted...
    //@example:section-name:end

Here `section-name` is a string you choose to refer to this section of code.  A single source file may contain multiple sections, and they can even be nested or overlapping.

(Do **not** include any spaces after the double-slash comment introducer, or else the directive will not be recognized.)

Then when you want to include this code in your tutorial page markdown, use the convention below:

    ```java
    :[source code](http://code.jgrapht.org/raw/master/jgrapht-demo/src/main/java/org/jgrapht/demo/YourExampleCode.java?example=section-name)
    ```

When the markdown template is expanded by [hercule](https://github.com/jamesramsay/hercule), the source code link will be expanded to the latest Java code.

## Code Extraction Rules

The code extraction is performed by a reverse proxy (code.jgrapht.org) which filters raw source file content from github.  It uses these rules:

* The URL `code.jgrapht.org/raw/master/xyz` is routed via `github.com/jgrapht/jgrapht/raw/master/xyz` (non-raw requests are not currently supported)
* The URL `code.jgrapht.org/raw/user/user-id/repo/branch/xyz` is routed via `github.com/user-id/repo/raw/branch/xyz` (to allow for testing while pull requests are under development)
* Files with an extension other than `.java` are returned directly without any filtering 
* For a .java file, if the referring URL lacks an example query, the entire source file is returned, but with all directive comments stripped
* If the the URL contains an `?example=` query, but there is no corresponding begin directive in the source file, an empty file is returned
* Otherwise, only the portion of the source file starting after the begin directive for the referenced example and terminating before the corresponding end directive will be returned, with any other directive comments stripped.  (This is what allows sections to be nested or overlapping.)
* If a begin directive lacks a corresponding end directive, then the section continues all the way to the end of the file.
* If multiple begin directives exist with the same referenced section name, then the corresponding sections will be concatenated to produce the final result.

The reverse proxy filtering is performed by [a bash script](http://code.jgrapht.org/sliceExampleCode).
