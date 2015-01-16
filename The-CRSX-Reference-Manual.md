# Introduction

This document is the reference manual for CRSX v3.X. It provides information about the CRSX syntax and semantic, as well as its correspondence to core CRSX. 

Disclaimer: there is not much yet and written as needed (as opposed as in logical order)


## Running Factorial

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

# Simple Term Syntax

```ANTLR

term      : variable
          | variable variables '.' term 
          | simple
          ;

variable  : VARIABLE 
          | VARIABLEQ
          ;

variables : variable variables?;

simple    : properties? CONSTRUCTOR arguments?
          | LITERAL
          ;

properties : '{' property? '}';

property   : (variable ':' term 
           | LITERAL ':' term
           | CONSTRUCTOR ':' term) (';' property)?
           ;

arguments  : '[' terms ']';

terms      : term (',' terms)?;

UPPER       : [A-Z];
LOWER       : [a-z];
ALNUM       : [0-9a-zA-Z];
SPACE       :  '\t' | '\n' | '\v' | '\f'
CONSTRUCTOR : ((UPPER|[_$])(ALNUM|[_$-])*|['']([^''\\]|\\[0-3]?[0-7]?[0-7]|\\[^0-7\n])*[''])
LITERAL     : ([""]([^""\\]|\\[0-3]?[0-7]?[0-7]|\\[^0-7\n])*[""]|[0-9+-][0-9]*([.][0-9]+)?([Ee][+-]?[0-9]+)?)
VARIABLE    : (LOWER|"\302\271")((ALNUM|[_-])|"\302\271"|"\341\265\207"|"\313\242")*
VARIABLEQ   : ("\302\271")?[v]([""]([^""\\]|\\[0-7][0-7]?[0-7]?|\\[^0-7\n])*[""]|['']([^''\\]|\\[0-7][0-7]?[0-7]?|\\[^0-7\n])*("\341\265\207")?[''])    

```
    

![](http://latex.codecogs.com/gif.latex?%5Clambda%20x.x%20%5Crightarrow%20x)