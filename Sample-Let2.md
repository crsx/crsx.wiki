# CRSX Sample Tutorial - Let2

The purpose of this sample is to introduce variables and bindings - lambda and meta-substitution.

## Variables and Bindings

CRSX is higher-order term rewriting, and so far we've discussed a number of simple tutorials of term rewriting, but nothing higher-order.  Here goes...

It's useful to be able to write term trees that are templates of term trees with spots to be filled in later.  The spots are variables and rather than ever apply values to these bindings per-se, we exclusively meta-substitute.

## Variables

Let's get more concrete - a variable in CRSX syntax is any bare word including the simple case of a single letter --- so **a**, **b**, **x**, **y**, **z**, ***abc***, ***xyz***, and ***iamavariable*** are all variables --- as opposed to quoted words which are strings.

