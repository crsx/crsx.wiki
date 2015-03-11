CRSX uses [Sphinx](http://sphinx-doc.org) for its documentation which is hosted on [Github Pages](http://crsx.github.io/crsx/).

For documentation editors
=========================

Sphinx must be installed on your system. Just follow the [directions](http://sphinx-doc.org/latest/).

Sphinx file format is ReStructuredText, which is explained on their website: http://sphinx-doc.org/latest/contents.html 

The CRSX documentation source code has its own project [crsxdoc](https://github.com/crsx/crsxdoc). In order to make changes to it, you first need to make a crsxdoc clone on your local machine:

    git clone https://github.com/crsx/crsxdoc.git crsxdoc

For publishing on github pages, the best is to checkout the gh-pages branch as a build subdirectory, like this:

    crsxdoc$ mkdir build
    crsxdoc$ cd build
    crsxdoc/build$ git clone https://github.com/crsx/crsx.git html
    crsxdoc/build$ cd html
    crsxdoc/build//html$ git checkout gh-pages

Then to generate the html files, use this command:

    crsxdoc$ make html

which should produce some html files in doc/sphinx/build/html.

To publish, just push changes to the gh-pages branch:

    crsxdoc/build/html$ git push