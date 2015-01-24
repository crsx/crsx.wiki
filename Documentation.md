CRSX uses [Sphinx](http://sphinx-doc.org) for its documentation which is hosted on [Github Pages](http://crsx.github.io/crsx/).

For documentation editors
=========================

Sphinx must be installed on your system. Just follow the [directions](http://sphinx-doc.org/latest/).

Sphinx file format is ReStructuredText, which is explained on their website: http://sphinx-doc.org/latest/contents.html 

The CRSX documentation is in [doc/sphinx](https://github.com/crsx/crsx/tree/master/doc/sphinx). 

For publishing on github pages, the best is to checkout the gh-pages branch as a build subdirectory, like this:

    doc/sphinx$ mkdir build
    doc/sphinx$ cd build
    doc/sphinx/build$ got clone https://github.com/crsx/crsx.git html
    doc/sphinx/build$ cd html
    doc/sphinx/build/html$ git checkout gh-pages

Then to generate the html files, use this command:

    doc/sphinx$ make html

which should produce some html files in doc/sphinx/build/html.

To publish, just push changes to the gh-pages branch:

    doc/sphinx/build/html$ git push