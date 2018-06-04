This page documents how the [JGraphT website](http://www.jgrapht.org) gets deployed.  

## Old Way

Currently, we serve the website via Github Pages from the https://github.com/jgrapht/jgrapht.github.com repository.  No markdown is used, and only Javadoc for the latest release is published.  No HTTPS support is enabled.

## New Way

We are transitioning over to new infrastructure as described below.

### Website Source

The sources for the website are checked into the main JGraphT repository under the [docs directory](https://github.com/jgrapht/jgrapht/tree/master/docs)

These include:

* Gemfile for Jekyll Github Pages setup
* HTML/CSS/images for main page (needs to be revamped and converted to markdown)
* mathjax configuration Javascript (support for math formulas in Javadoc)
* guide:  markdown for user guide
* guide-templates:  template Markdown for user guide, with links to code examples

### Website Target

We use [Travis CI Deployment](https://docs.travis-ci.com/user/deployment/pages) support to update the website automatically after every successful commit on the master branch.  The deployment target is the [gh-pages branch](https://github.com/jgrapht/jgrapht/tree/gh-pages), from which the site is served via Jekyll.

### Markdown Expansion

During deployment, we expand the Markdown files in the guide-templates directory using [hercule](https://github.com/jamesramsay/hercule) for transclusion.  As an example, [this source template](https://github.com/jgrapht/jgrapht/blob/gh-pages/guide-templates/LabeledEdges.md) gets expanded to [this final markdown](https://fruitbat.jgrapht.org/guide/EX-LabeledEdges).  The example code gets extracted from the [latest Java source code](https://github.com/jgrapht/jgrapht/blob/master/jgrapht-demo/src/main/java/org/jgrapht/demo/LabeledEdges.java)

Expanded markdown get written into the guide directory, making it easier to cross-link between generated and [non-generated markdown](https://fruitbat.jgrapht.org/guide/UserGuide).

When editing example Java code, be careful not to disturb the [[comments used for controlling extraction|How-to-add-example-code]].  And read the referencing templates to make sure that your changes will not lead to inconsistencies with the surrounding text.

### Javadoc

During deployment, we also publish a number of javadoc directories:

* [javadoc](https://fruitbat.jgrapht.org/javadoc):  latest release Javadoc
* [javadoc-SNAPSHOT](https://fruitbat.jgrapht.org/javadoc-SNAPSHOT) latest Javadoc for master branch corresponding to SNAPSHOT build
* [javadoc-x.y.z](https://fruitbat.jgrapht.org/javadoc-1.0.0):  one for each version starting from 1.0.0 (including latest release)

The released Javadoc is obtained from the [jgrapht-javadoc repository](https://github.com/jgrapht/jgrapht-javadoc).  When we make a release, we check in two copies of the javadoc for the new version:  once in a new javadoc-x.y.z directory, and once overwriting the existing javadoc directory.  Then we force a build on the master repository to republish the website.

The SNAPSHOT javadoc is built automatically as part of each deployment.

### HTTPS

HTTPS is enabled for the new site.  Old HTTP links will automatically redirect to the corresponding HTTPS link.

### Local Testing

When editing the website, you can test your changes via local deployment as follows.

Prerequisites:

* ruby
* nodejs

Install utilities:

    gem install bundler
    npm install -g hercule

Build JGraphT including SNAPSHOT Javadoc:

    mvn clean install

Expand markdown and javadoc:

    export TRAVIS_BUILD_DIR=/path/to/your/clone/of/jgrapht
    cd ${TRAVIS_BUILD_DIR}
    etc/expandMarkdown.sh
    etc/downloadJavadoc.sh
    mv target/site/apidocs docs/javadoc-SNAPSHOT

Run:

    cd ${TRAVIS_BUILD_DIR}/docs
    bundle exec jekyll serve

Now you can browse your locally published site at http://localhost:4000
