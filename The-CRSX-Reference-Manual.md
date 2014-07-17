# Introduction

This document is the reference manual for CRSX v4.

Disclaimer: there is not much yet and written as needed (as opposed in logical order)

# Rules

## Pattern matching

This section describes how pattern matching works, in particular for meta expression with binders.

For instance, the pattern:
     P[x y.#[x, y]]

matches a term P with one argument, an abstraction with two binders. It also says `#` depends on the 2 binders x and y. The order in which the binders are specified in the `#` is not relevant.


![](http://latex.codecogs.com/gif.latex?%5Clambda%20x.x%20%5Crightarrow%20x)