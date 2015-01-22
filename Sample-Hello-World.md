# CRSX Example: Hello World

### Introduction

This Hello World sample program is nearly trivial.  The point here isn't really to show you the program as much as to get you started with basic CRSX terminology.  We're assuming you already completed the tutorial on getting started and downloaded the project and made it, and now you can compile and run a tiny one-line program.

### Location

This sample CRSX program is in the directory **samples/hello-world**.
The program itself is at **samples/hello-world/hello-world.crs**

### File Extension

CRSX source files are by convention given a ".crs" suffix.

### Build

    cd samples/hello-world
    make -j1

### Build Warnings!

In order to make this program as simple as possible, we took some "liberties" - nothing so severe that it would cause a build error, but it does result in two warnings.  You can ignore these for now.  Explaining them would require jumping ahead, so for now just ignore them.

### Program

If you look in the code, it's a very simple program:

    Hello-World[(
    
    $Lax;
    
    Go :: State;
    Go  → Hello-World;
    
    )]

### CRSX Namespace

The first and last line are just setting up a namespace to put the contents of the file into.  In this case, we name our namespace "Hello-World".  You can generally use a name that explains the contents of this CRSX module to you for any file - and it would be reasonable to have that name match the name of the file - in this case hello-world.crs.

### $Lax

Inside our namespace, one line is:

    $Lax;

This is a directive to CRSX telling it that we plan to be a little bit lax in our program - in particular we might not pre-announce our plans --- so we might leave an input variable unused, effectively discarding its value, without meta-tagging that we intend to discard that variable.

One of the most common programming errors in term rewriting is accidentally discarding a value - and thus CRSX can in Strict Mode error on this when you don't pre-announce your intention to discard that value.  This can dramatically help in debugging.  On the other side, the compiler can obviously detect that you discarded the value by not using it - and it isn't confused - so it can just continue on its way without forcing you to go through the trouble of telling it.

Do you prefer more errors keeping you from hurting yourself or a system that won't bother you when you know what you're doing?  The first option is the default, and the second option requires the $Lax directive.

In many of the tutorials it is useful to use $Lax so that the sample code is a little bit less verbose and we can concentrate on what it's really doing.  For this particular example, we're even triggering intentional warnings beyond Lax - warnings that should be cleaned up regardless - so we definitely are turning on $Lax mode.

### Sort

There are only two more lines to this program.  One sort and one rewrite rule.

Here's the sort declaration:

    Go :: State;

This means that there is a term named "Go" which is a functional term and is of the sort named "State".

For now you can think of a "Sort" as a "Type" in other languages.  We touch on explaining sorts more in a later tutorial [here](https://github.com/crsx/crsx/wiki/Sample%20Butterfly#sorts).

In particular Go is a function that takes no arguments and this is declaring the type of the function.

### Rewrite rule

Here's the rewrite rule itself:

    Go  → Hello-World;

This looks kind-of straightforward, "Go" arrow "Hello-World" --- so, the system will always rewrite the term "Go" into the term "Hello-World".

### Unicode Characters

One thing you can already see is that CRSX requires use of non-ASCII unicode codepoints.  The most prevalent is the arrow character which you see here, and there are others.  Use of these characters is somewhat controversial because they are harder to type.  The advantage is that they don't interfere with other characters.  They are also easier to see sometimes - such as an arrow which is clearer than a dash followed by a greater-than.  But the key advantage is not overlapping with programming-language characters from the source and target languages and it is a questionable choice - and for now you just have to know that CRSX made this choice.

### Pattern

The left-side of a rewrite rule is called a "Pattern" - simply enough it is a pattern that matches some possible term trees.  If it matches, then this rule can rewrite, sometimes informally called firing- as in "this rule can fire".  If it doesn't match, then this rule can not rewrite.  It can match early in the program execution, or later, once or arbitrarily many times.

In this example the pattern is "Go" but in later tutorials we will also introduce meta-variables which are variables that can match any sub-part of the term tree in the pattern.

### Contractum

The right-side of the rule is called its contractum.  The terms matched by the pattern on the left are transformed into the contracted terms on the right.  If meta-variables were used on the left, then they "contain" their matched terms and can be used at the right.

A rule may result in more and larger terms on the right than the left - but the idea is that in general over time we are "reducing" the program to a normal form - thus the terminology of contracting towards that reduced normal value.

### Run

    /crsx/samples/hello-world$ ./hello-world term=Go
    Hello-World

You gave the executable the term "Go" and it faithfully rewrote it into the term "Hello-World".
It's not much, but you have successfully completed your first rewrite!

### Next Steps

If you want to read up on rewriting as a theory, there are lots of resources on the web.

If you want to play with CRSX, you can continue with the other tutorials which aim to slowly build up your knowledge of both term rewriting and CRSX features in particular.