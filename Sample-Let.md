# CRSX Sample Tutorial - Let

The purpose of this sample is to introduce hashes (properties / environments) and cookies.

# Environments

By now you know that data in CRSX is a **CRSX term** which can actually have a sequence of sub-terms and thus it is really a tree of terms --- sometimes known as a **term tree**.

So far we had omitted something [advanced: actually more than one thing, but this tutorial adds one].
Every CRSX term can also have a list of properties on it - this means some mapping from keys to values.  It sounds like a hashset and you can certainly think of it that way.  You can also very usefully think of it as an environment.

Some possible uses:

* Any normal compiler will need to keep track of some configuration parameters.
* Any normal compiler will keep a symbol table.
* An object or type might have unordered data which could be stored as a hash.

### Keys

The key to an environment can be a string or it could be a CRSX variable.  (Not a meta-variable.)

### Values

The value stored at a key can be any CRSX term.

# Let

In the let sample language, we have one sort - a **Statement**.

    Statement ::=( Literal[$Number] ; Variable[$String] ; Let[$String, $Number, Statement] ; ) ;

As you can see, this is a very limited programming language, and we will be able to fully optimize away the entire program at compile time.

A literal is always a number, a variable is named by a string and it is bound in a Let statement that binds it to a number and not even to another variable, and then allows that bound variable to be used in a body of the let.

[Advanced:  A real let construct defined in CRSX would likely use a CRSX variable which is very powerful and exactly appropriate here.  We might add another tutorial for that.  This tutorial is more introductory and is a first introduction to environments and cookies.]

Since this language is so simple that we can fully compile it away to a number, let's do that:

    {$String:$Number}Compile[Statement] :: $Number;

This function **Compile** takes a statement which might have an arbitrary nested number of lets and turns it into the number that would actually be returned.

There's something new in this sort --- you must have noticed by now --- before the function name it has more sort information in curly braces:

    {$String:$Number}

This is defining the sort of the environment - in this case it is the environment on a function term, but someone could have defined a sort on a data term in the same way.  So far, we've never had any environments on our terms (neither data terms nor function terms) so we hadn't seen this yet.

Before the colon ":" is the sort of the keys and after it is the sort of the values.  Simple enough so far.

So this environment/properties/hash - it maps strings to numbers.  Which is just what we need to remember the values at every let-bound variable.

Ok, straightforward.  Let's look at the rules.

First, the base case.  What if I just get a Literal - then it is the answer:

    {#E}Compile[Literal[#num]] → #num;

Note that I pattern-matched the entire environment into a single meta-variable #E.  And then I discarded it entirely in the contractum.

Next - What if I see a Let and need to record its value in the environment?

    {#E}Compile[Let[#str, #num, #body]] → {#E; #str:#num} Compile[#body];

Note that the environment is grabbed at the left-side in the pattern and copied into the right-side using the same meta-variable #E - that's very important to propogate all of definitions that I've already seen.

Other than that - compiling the Let means just compiling the body, except with an augmented environment that maps the Let's string name to the Let's number value.  Note that if this string was already defined in the environment, then this new value would just overwrite the old value.  If it was not defined, then this would define it.

Finally - What if I see a variable and need to get its value out of the environment

    {#E ; #str:#num}Compile[Variable[#str]] → #num;

Here, I pattern match the environment at the left to include the relevant #str string value that I pattern match in the name of the variable.  Then I grab the value it was mapped to.

Warning: In this case, I'm discarding the #E on the right side, but if I did not discard it then it would match the entire environment - including the #str mapping - even though that looks separate in the pattern, that's just special about the syntax for pattern matching environments.

## Running

Ok, that's the whole program.  It is a very simple language.

### Run successfully

    /crsx/samples/let$ ./let term="Compile[Let[x, 2, Variable[x]]]"
    "2"

Here I ran "Let x=2 in x" and it compiled down to "2".

### Run unsuccessfully

Our previous tutorial samples generally had the ability to always complete successfully but this one does not.  Consider what would happen if the program used a variable name that it had not bound.

The program would rewrite just fine down until Compile[] on the unbound Variable.  At that point we would try to run this rule:

    {#E ; #str:#num}Compile[Variable[#str]] → #num;

But it wouldn't fire because of the lack of the binding in the environment.

Consider this program:

    Let[x, 2, Variable[y]]

We can think of this as "Let x=2 in y".  The Let will bind an environment of {x:2}, and then the Variable won't compile.  Variable[y] will pattern-match #str to "y", but the environment of {x:2} has no "y" key so therefore it can't bind #str to any key in the environment.  So it just can't fire this rule:

    {#E ; #str:#num}Compile[Variable[#str]] → #num;

In a real CRSX program, we would have coded defensively and added another rule for not matching the variable name in the environment and that rule would have yielded an error - so the program would have compiled successfully with an error such as "Variable name not bound".

In this tutorial we did not add any other rule, so no rule can fire.  This means that the final answer for the program includes the Compile[] function term --- because it could not be rewritten.

### Normalization

In general, CRSX can be mathematically proven to always normalize any program to a single normal form.  That statement deserves its own tutorial because it's that statement which gives a great deal of power and utility to the language.

One key point of this tutorial is that while it might normalize to a special correct singular final normal form - that form might include one or more un-re-written functions.  We call these cookies.

### Cookies

Cookies are that simple - they are functions that never went away.  In general, a cookie means that something went wrong - a rule you forgot to implement, an unexpected input, a bug in one of your rules.

There is a setting to ask CRSX to warn you about every such missing piece - really programmers should use it and close all these gaps - but in practice lots of people like to say "yeah, yeah, I know but that can never happen because of how I did the thing" - and once he ignore enough of them then the signal-to-noise ratio makes the remaining warnings sufficiently useless that you turn off the setting.  We would like to evolve this particular warning so that it because more usable and people would tend to leave it turned on, since we feel that would be useful.  But for now we understand that it's generally turned off.

### Intended Cookies

The main positive intended use of a Cookie is to help in debugging.  You can insert some arbitrary new term wrapper in a rule that you want to inspect - then that wrapper will never get re-written since it is new and there are no rules to rewrite it.  Since it isn't rewritten, it becomes a "cookie" that lasts until the end of the program and protects its contents so that you can examine them at the end of the program.  That's why it's called a cookie.

### Example

Back to our sample program, if you actually try running on the missing case then you see the cookie:

    /crsx/samples/let$ ./let term="Compile[Let[x, 2, Variable[y]]]"
    {x_1 : "2"}Compile$3[y_2]
    //Cookies found:
    //   Compile$3[y_2

Here you see that the final answer of the program is:

    {x_1 : "2"}Compile$3[y_2]

It knows that the answer is to Compile[y] but it doesn't know how, and the environment there has "x" bound to 2 --- all just as we would expect.

Next the code printing this final normalized term notices that Compile (or in this case Compile$3 which is generated by the dispatchifier from Compile - see a previous tutorial about that) - it notices that this is a function term which therefore counts as a cookie, and it tells you which cookie was found.

In this sort one-line output we could have trivially noticed that ourselves.  But in a starndard output that can easily be thousands of lines if not longer with several cookies in it - one cookie will tend to yield more cookies - then it is very useful to be pointed to the list so that you can easily guess which one is the root cause of the problem.

# What you learned

In this tutorial you learned about environments and cookies.  You should have at least a sense of how to use environments, and at least a rudimentary sense of what a cookie is, when it comes around, and how to fix it when it shows up.
