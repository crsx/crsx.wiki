# Introduction

This document is the reference manual for CRSX v4.

Disclaimer: there is not much yet and written as needed (as opposed in logical order)

# Rules

## Pattern matching

This section describes how pattern matching works, in particular for meta expression with binders.

For instance, the pattern:
     P[x y.#[x, y]]

matches a term P with one argument, an abstraction with two binders. 

    Design issue: is the order of the meta-arguments relevant? 
    For instance, is this pattern P[x y.#[y, x]] exactly the same? 
    The CRSX interpreter suggests they are not.





![](http://latex.codecogs.com/gif.latex?%5Clambda%20x.x%20%5Crightarrow%20x)