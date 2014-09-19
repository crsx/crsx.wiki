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

## Installation

CRSX is hosted on github.com. To download and compile the code, type the following commands in a terminal:

    git clone https://github.com/crsx/crsx.git
    cd crsx
    make 

This is assuming all required libraries have been downloaded and installed in the `crsx/lib` directory.

## Running a sample

From the CRSX root directory, type the following commands in a terminal:

    cd samples/fact
    ../../bin/crsx compile fact.crs
    ./a.out term=8 wrapper=Start

You should see `'@'["3.6288E+06"]`

Each rewriting step can be observed by turning on tracing, as follows:

    ./a.out term=8 wrapper=Start crsx-debug-steps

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