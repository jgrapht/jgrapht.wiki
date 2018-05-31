This page documents how the [JGraphT website](http://www.jgrapht.org) gets deployed.  

## Old Way

Currently, we serve the website via Github Pages from the https://github.com/jgrapht/jgrapht.github.com repository.  No markdown is used, and only Javadoc for the latest release is published.

## New Way

We are transitioning over to new infrastructure as described below.

### Website Source

The sources for the website are checked into the main JGraphT repository under the [docs directory](https://github.com/jgrapht/jgrapht/tree/master/docs)

These include:

* Gemfile for Jekyll Github Pages setup
* HTML/CSS/images for main page (needs to be revamped and converted to Markdown)
* mathjax configuration Javascript (support for math formulas in Javadoc)
* guide:  Markdown for user guide
* guide-templates:  template Markdown for user guide, with links to code examples

** Website Target

We use [Travis CI Deployment](https://docs.travis-ci.com/user/deployment/pages) support to update the website automatically after every successful commit on the master branch.  The deployment target is the [gh-pages branch](https://github.com/jgrapht/jgrapht/tree/gh-pages), from which the site is served via Jekyll.

