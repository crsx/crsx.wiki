# Introduction

This document is the reference manual for CRSX v3.X. It provides information about the CRSX syntax and semantic, as well as its correspondence to core CRSX. 

Disclaimer: there is not much yet and written as needed (as opposed as in logical order)

# Getting Started

## System requirements

CRSX has been tested on OSX and Ubuntu. 

`git` must be installed on your system, as well as `make`.

ICU is required to compile CRSX. You can install it as follows:
* on OS X: either use macport or homebrew. 
* on Ubuntu: 
     * type `sudo apt-get install libicu52` (or older/newer version)   
     * type `sudo apt-get install libicu-dev`

## Download

CRSX is hosted on github.com. To download and enter the directory, type the following commands in a terminal:

    git clone https://github.com/crsx/crsx.git
    cd crsx

## Installation

The code needs to be compile using this command :
 [Note: The -j1 to turn off parallel make is because of a temporary bug in the makefile that would build in the wrong order and error.  It tends to only matter the first time you make, subsequent incremental makes should be fine parallel.]

    make -j1

This might take a few minutes.

If you get this compilation error:

    gcc -g -Wall -I. -DCRSX_ENABLE_PROFILING -DDEBUG -g -c crsx.c -o build/crsx.o
    crsx.c:11:30: fatal error: unicode/umachine.h: No such file or directory
    #include <unicode/umachine.h>
                              ^
    compilation terminated.

it means ICU hasn't been installed on your system. See above for instructions.

## Running a sample

From the CRSX root directory, type the following commands in a terminal:

    cd samples/factorial
    make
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