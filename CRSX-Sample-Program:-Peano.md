# CRSX Example: Peano

### Introduction

This Peano arithmetic sample program is extremely simple.  CRSX gets complicated pretty quickly, which is because it's enabling very short and very powerful programs - to encode something powerful in a short program is an advantage that CRSX has traded-off.  This example is sufficiently simple that it is straightforward to understand the CRSX and start using the program.

### Location

This sample CRSX program is in the directory samples/peano.
The program itself is at samples/peano/peano.crs

### Build

    cd samples/peano
    make

### Run

    /crsx/samples/peano$ ./peano term="Multiply[Plus[S[Z],S[Z]],S[S[S[Z]]]]"
    S[S[S[S[S[S[Z]]]]]]

### Discussion

The sort of Peano is defined as having two possible constructors/forms.  It is either zero or a successor of some other Peano number:

    Peano ::= ( Z ; S[Peano] ;);

The sort of the Plus function (technically a function term) is that it takes two Peano numbers (two terms of Peano sort which was just defined), and is itself of Peano sort - from a function perspective think that it takes to Peano numbers and returns a Peano number.

    Plus[Peano, Peano] :: Peano;

The implementation of Plus is also straightforward.  The first argument to it is a Peano number (that is guaranteed by the sort of Plus!)  By the sort of Peano we know that it is either zero (Z) or a sucessor (S), so we have a rewrite for each (for completeness).

    Plus[Z,     #2] → #2;
    Plus[S[#1], #2] → S[Plus[#1, #2]];

Let's take a closer look at these rules.

Meta-variables in CRSX start with the hash sign "#", and can pattern match anything in that spot.  The names can get much more elaborate but the simplest convention is to name the meta-variable that matches the second argument "2" because it is the 2nd argument - thus "#2".  For the first argument, for the first rule Z is sufficient, but for the second rule with S we know from the sort of Peano that it must be the successor of a Peano - thus we use a #1 meta-variable there - to match any number at all.

So far we've looked into the patterns - how about the contracta?  The first contractum is simple enough - zero plus something is just that something itself - so #2 - which was defined based on where it matched in the pattern.  For the second rule, the contractum is still fairly simple - (n+1)+m = (n+m)+1 - which reduces the left-hand argument or first argument, thus brining it closer to the zero (Z) base-case.

Now that you've mastered addition, it's simple to understand the CRSX for basic Peano multiplication:

    Multiply[Peano, Peano] :: Peano;
    Multiply[Z,     #2] → Z ;
    Multiply[S[#1], #2] → Plus[Multiply[#1,#2], #2] ;

And that's it!  You can try running some basic arithmetic, and count the number of S constructors in the output to make sure it all worked.

### Debugging

The simplest way to debug a CRSX rewrite program is with the command-line argument "crsx-debug-steps".

[Warning:  The debug output format might be changing substantially.  This is current January 2015.]

The makefile actually generated two versions of the 'peano' executable.  The 'real' one is in our same directory as 'peano' and we tried it out above.  For understanding the rewrites more easily against our rules in our peano.crs file, we can instead start debugging wiht the peano-strict/peano executable.  [Warning: Easier to understand debug trace is _not_ the definition of --strict, it just happens to work out for this simple example, and is thus useful for this tutorial.]

Try this:

    /crsx/samples/peano$ ./peano-strict/peano term="Plus[Z,Z]" crsx-debug-steps
    // STEP(1): Plus[0] (69,8) ============
         Plus[Z, Z]
    //Cookies found:
    //   Plus[Z
    // STEP-OK(1): (72,9) ==============
         Z
    //   ========
    Z

What's happening here?  A CRSX program execution is a sequence of rewriting steps - each one rewrites a single rule from the CRSX source from a pattern to a contractum.  [Look ahead:  In real-world CRSX programs the dispatchifier will have rewritten most rules into dozens of lower-level rules which are the ones actually rewriting and steping, but for this example we're stepping through the rules we directly encoded.]

The "STEP" is an indicator that we matched a pattern and are starting to rewrite that rule.
"STEP-OK" indicates that we finished that rewrite.

The STEP and STEP-OK both have a step number which enables matching-up the two parts of a rewrite.  In between, several sub-rules might have completed.

The STEP lets us know what Term matched, and the STEP-OK what it rewrote to.

Any time a term is printed, if there are function terms and not only data terms then it warns us that a cookie was found.  This might be removed from the dump soon.

The above run was trying to add (0+0) which is pretty straightforward and only took a single step/rewrite.

STEP(1) tells us that it is pattern matching on Plus[Z,Z].
STEP-OK(1) tells us that it rewrote that to Z.

The rule envoked was obviously this one:

    Plus[Z,     #2] → #2;

If we want to run two rewrites/steps instead of one, we can compute (1+0):

    /crsx/samples/peano$ ./peano-strict/peano term="Plus[S[Z],Z]" crsx-debug-steps
    // STEP(1): Plus[0] (72,9) ============
         Plus[
          S[Z],
          Z]
    //Cookies found:
    //   Plus[S
    // STEP-OK(1): (78,10) ==============
         S[
          Plus[Z, Z]]
    //Cookies found:
    //   Plus[Z
    //   ========
    // STEP(2): Plus[0] (82,11) ============
         Plus[Z, Z]
    //Cookies found:
    //   Plus[Z
    // STEP-OK(2): (85,12) ==============
         Z
    //   ========
    S[Z]

Step 1 rewrites Plus[S[Z],Z] to S[Plus[Z,Z]].
Step 2 rewrites the new inner Plus[Z,Z] to Z.
Putting this inner Z into the place that used to have Plus[Z,Z], we get S[Z].

You can try larger numbers.  Our initial example of ((1+1)*3)=6 only takes 8 steps so it's still easy to follow, and obviously Peano programs can get arbitrarily large.

### Simplified and Dispatchified Rules

The simplifier and to a greater extent the dispatchifer are components of the CRSX compiler that greatly simplify rules by turning a few more complex rules into many more much simpler rules.  It causes a very large increase in the number of rules, but each is much simpler and easier to generate efficient code for.

To see these rules, we want to generate a *.crsD file for our *.crs file.  The CRSX compiler can not at this point generate a .crsD file, so we use the CRSX interpreter in Java to generate it - this is much much slower than the CRSX compiler, but for a tiny program like this it's obviously near instantaneous.

    /crsx/samples/peano$ make peano.crsD

Now look at the file peano.crsD - and compare to our original peano.crs.

Let's compare our simplest rule from peano.crs:

    Plus[Z,     #2] → #2;

Simple enough - Plus where the first argument (sub-term) is zero (Z), just returns (rewrites to a contractum of) the second argument (sub-term).

Now let's see what that becomes in the dispatchified rules:

    'Plus-1$Plus$Z'[CompileType[Dispatch]] : Plus[Z, #0] → Plus$2[#0] ;

This rule has been given a name which is a mangled form of the original name to specify the case - and it's pretty human-understandable - "Plus", "-1" the first rule for Plus, "Plus", on a "Z" term.  There is also a qualifier of "CompileType[Dispatch]" because it is dispatching.  Let's ignore most of that for now and concentrate on the rule itself:

    Plus[Z, #0] → Plus$2[#0] ;

It recognizes the first argument as zero (Z), and keeps the second argument, but instead of just returning it, it calls a new generated helper function Plus$2 that will now have to return that Peano number argument.

Looking a little later in peano.crsD, we can find the sort and rewrite rule for Plus$2:

    Plus$2[Peano] :: Peano ;
    Plus-1[CompileType["Contract"]] : Plus$2[#2] → #2 ;

You see that the sort is as we would expect - it takes that second Peano argument and returns it.  And other than a name for the rewrite rule "Plus-1" and a qualifier CompileType["Contract"], we have the simple actual rule:

    Plus$2[#2] → #2 ;

This is very straightforward - it takes its argument and returns it.

So overall, we started with this handwritten rule:

    Plus[Z,     #2] → #2;

And generated these rules:

    Plus[Z, #0] → Plus$2[#0] ;
    Plus$2[#2] → #2 ;

In this case it seems overly simplified.  [Advanced Note:  That's what the --strict flag is really about - it's optimizing away the term overhead extra simplification.]

In more complex cases, it's clear that this simplifies the rewriting to one step at a time.

Regardless, these greater number of simpler rules are the ones actually being rewritten by the generated code.

### Debugging Dispatchified Rules

Now let's apply our debug trace to the real rules being run:

    /crsx/samples/peano$ ./peano term="Plus[Z,Z]" crsx-debug-steps
    // STEP(1): Plus[0] (69,8) ============
         Plus[Z, Z]
    //Cookies found:
    //   Plus[Z
    // STEP-OK(1): (73,9) ==============
         Plus$2[Z]
    //Cookies found:
    //   Plus$2[Z
    //   ========
    // STEP(2): Plus$2[0] (76,10) ============
         Plus$2[Z]
    //Cookies found:
    //   Plus$2[Z
    // STEP-OK(2): (79,11) ==============
         Z
    //   ========
    Z

Here you see that Plus[Z,Z] is rewritten to Plus$2[Z], which is then rewritten to Z.

While you wouldn't have guessed that from the .crs file, it is the simplest thing after looking at the .crsD file.
