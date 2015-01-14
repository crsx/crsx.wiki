# CRSX Sample Program #1: Butterfly

This is the first CRSX sample program tutorial.

CRSX works with rewriting - modifying a program over time through steps as you progress from a source language to a target language.  As a first "hello world" example, this program follows the stages of the development of a butterfly as it passes through its stages of complete metamorphosis.

CRSX has two basic kinds of statements - sort declarations and rewrite rules.

### Sorts

Most programming languages have some notion of classes of instances - the general 'class' of things might be called its type or its class or in the case of rewritting the nomenclature is to say its sort.  Any of these words roughly correspond to some English sentence:

* What type of thing is a dog?  It's an animal.
* What sort of thing is a dog?  It's an animal.
* What's the class of things that a dog is a member of?  It's an animal.

As mentioned, in rewriting formalisms the convention is to use 'sort'.

In CRSX, a sort is declared like this:

    Stage ::=( Egg ; Larva ; Pupa ; Adult ; );

In this case, we define a sort named "Stage" which has one of four constructors and each of those constructors takes no arguments.

So one concrete instance of this sort would be Egg, and its sort would be Stage.

We refer to Egg as a "data term" - it is a term, and it is data as opposed to a function.

### Functions

Functions are under the covers really just terms also, but they are function terms as opposed to data terms.  A function is a term that takes subterms for the purpose of rewriting into a different term format.  It sometimes does this in many stages, thus utilizing other functions.  It can also use functions to rewrite the arguments to the function.  We can see all this in future tutorial samples.

For now, let's look at a very simple function whose term (constructor) is 'Metamorphosis'.

Its sort is defined like this:

    Metamorphosis[Stage] :: Stage;

The constructor is Metamorphosis, it takes one sub-term or argument of sort Stage, and it returns or is of sort Stage.  Someone new to rewriting might get a bit confused by the phrase "it returns or is" - so this is worth pausing on.  One possible term of sort Stage is 'Egg', therefore I'm allowed to use it as the sub-term for Metamorphosis as such:

    Metamorphosis[Egg]

Since a function term is really just a term under the covers, this itself is a term - so we can ask the question - of what sort is this term?   The delaration above tells us ":: Stage" which means that it is of the sort Stage.  So, one way to 'see' this term is as a full term in its own right of sort Stage.

What is the other way to see it?  As a function which takes the argument Egg and rewrites it to something else, and once all of the rewriting is complete that something else will be of some sort.  In other words, the value returned by the function is of some sort.  What sort will it be?  It will be of sort Stage, because of the same ":: Stage".

As an analogy, let's take a simple C++ function pow(x,y).  It takes two double values and returns a double.

    pow(2.0,3.0)

This function returns a double 8.0.  What is the type of the return value?  double.  What is the type of the C++ expression "pow(2.0,3.0)" - it is double.  Those two have to be the same type.

That's simple enough - so other than replacing the word 'type' with the word 'sort', what's special about rewriting or CRSX?   The difference is that the function term itself is a first-class term, and therefore this 'expression' does not need to be rewritten before the value can be used.  In programming terminology, evaluation can be delayed.

The complexity, simplicity, and power of this difference can be seen as we move to larger sample programs.

### Metamorphosis

We had this delcaration of the sort of the function Metamorphosis:

    Metamorphosis[Stage] :: Stage;

Now we add in the actual concrete rewriting rules for how to deal with every possible term that could be of the sort Stage - ie. each of the four constructors:

    Metamorphosis[Egg] → Metamorphosis[Larva];
    Metamorphosis[Larva] → Metamorphosis[Pupa];
    Metamorphosis[Pupa] → Metamorphosis[Adult];
    Metamorphosis[Adult] → Adult;

In this cute little sample, we are just progressing the butterfly one stage at a time through its metamorphosis.  Finally, once it is an adult butterfly, there is no more metamorphosis to do so the function just returns the Adult butterfly itself - think of this as the base case of the function.

### Compiling and Running

To compile this sample:

    /crsx/samples/butterfly$ make -j1

To run:

    /crsx/samples/butterfly$ ./butterfly term="Metamorphosis[Egg]"

This goes through the following rewrite stages:

     Metamorphosis[Egg]
     Metamorphosis[Larva]
     Metamorphosis[Pupa]
     Metamorphosis[Adult]
     Adult

And eventually the output is just "Adult".

[Advanced:  If you play with the debug trace, then you can also see the extra intermediate function terms inserted by the dispatchifier in addition to the terms that you're expecting.  We can discuss this more in a later tutorial example with Peano Arithmetic.]

### What you now know

After this tutorial you should know:

* What a sort is
* What a term is
* The difference between a data sort and a function sort
