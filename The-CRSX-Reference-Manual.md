# Introduction

This document is the reference manual for CRSX v3.X. It provides information about the CRSX syntax and semantic, as well as its correspondence to core CRSX. 

Disclaimer: there is not much yet and written as needed (as opposed as in logical order)

# Getting Started

## System requirements

CRSX has been tested on OSX and Ubuntu. 

`git` must be installed on your system, as well as `make`.

ICU is required to compile CRSX. You can install it as follows:
* on OS X: either use macport or homebrew. 
* on Ubuntu: type `apt-get install libicu52` (or older/newer version)   

## Download

CRSX is hosted on github.com. To download and enter the directory, type the following commands in a terminal:

    git clone https://github.com/crsx/crsx.git
    cd crsx

## Installation

Before compiling the code, you need all required libraries to be downloaded and installed in the `crsx/lib` directory.  This includes javacc.jar and antlr-runtime-3.1.3.jar - and for now that's all.  An easy enough way to do this is lazily - skip this step and proceed to the next step of compiling with 'make'.  For any missing dependency, the make script with stop telling you that you forgot it and where to get it from.  Put it in place where the make message tells you to and then try again.

Here's what happened to me in January 2015 - this exact list might get out of date but obviously the messages from the makefile should be up-to-date so just try it yourself:

    /crsx$ make
    Makefile:19: *** No javacc.jar found.  Get http://java.net/projects/javacc/downloads/download/oldversions%252Fjavacc-4.2.zip (or any later version), extract javacc-4.2/bin/lib/javacc.jar, and store it in lib/ as javacc.jar..  Stop.

I happened to have javacc.jar on my system, so I just copied mine over.  Then I tried again:

    /crsx$ make
    Makefile:22: *** No lib/antlr-runtime-3.1.3.jar found.  Get http://www.antlr.org/download/antlr-runtime-3.1.3.jar and store it in lib/ as antlr-runtime-3.1.3.jar..  Stop.

As you can see, the messages are pretty self-explanatory.

Once all dependencies are in place, you can compile the code:

    make

This might take a few minutes.


## Running a sample

From the CRSX root directory, type the following commands in a terminal:

    cd samples/factorial
    ../../bin/crsx compile fact.crs
    ./fact term=8 wrapper=Fact

You should see `"40320"`

Each rewriting step can be observed by turning on tracing, as follows:

    ./fact term=8 wrapper=Fact crsx-debug-steps

## Typing Unicode Characters

CRSX input consists of a sequence of unicode characters. Some CRSX operators and markers are characters not commonly found on standard keyboards. 

On `OS X`, one easy way to type CRSX characters is to define a custom keyboard layout. A US keyboard layout for CRSX is available in  `crsx/ide`. Copy `US-CRSX.keylayout` in `~/Library/Keyboard Layout` and reboot your computer. Activate the new keyboard layout in `System Preferences -> Keyboard -> Input Sources`

On Ubuntu, XComposer is used. (a composer file should be provided)

# Lexical Structure

## Constructor

A `constructor` is a sequence of characters following this grammar:

    CONSTRUCTOR        : (CONSTRUCTOR_PREFIX | CONNECTOR PART) (CONNECTOR PART)*

    CONSTRUCTOR_PREFIX : UPPER ALPHANUMERIC*
                       | OTHER+
                       | any unicode characters except lower case ones 
    CONNECTOR          : "-" | "_" 
    PART               : (CONSTRUCTOR_PREFIX 
                       | VARIABLE_PREFIX 
                       | METAVARIABLE_PREFIX 
                       | NUMERIC 
                       | ATOM | STRING )? >
    ALPHANUMERIC       : UPPER | LOWER | DIGIT
    UPPER              : ["A"-"Z","_","$","\u00C0"-"\u00D6","\u00D8"-"\u00DE"]
    LOWER              : ["a"-"z","\u00DF"-"\u00F6","\u00F8"-"\u00FF"]
    DIGIT              : ["0"-"9"]
    OTHER              : ["@","^","*","+","-","`","|", "/","!","?","%","=","~",":","\u2190"-"\u21ff"]

Here some examples of constructor:

    Cons
    $Cons
    _Cons
    


## Variable

# Rules

## Pattern matching

This section describes how pattern matching works, in particular for meta expression with binders.

For instance, the pattern:
     P[x y.#[x, y]]

matches a term P with one argument, an abstraction with two binders. It also says `#` depends on the 2 binders x and y. The order in which the binders are specified in the `#` is not relevant.


![](http://latex.codecogs.com/gif.latex?%5Clambda%20x.x%20%5Crightarrow%20x)