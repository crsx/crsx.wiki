# CRSX Sample - Family

### Location

You can find this sample in the directory /crsx/samples/family

### CRSX Text Mode

CRSX Text Mode is really just a CRSX module that is part of the base CRSX project which is designed to make text manipulation easier.  While compilers rarely manipulate text at a large scale, they often want to do small amounts of text manipulation, such as while constructing error messages.  In these cases, CRSX Text Mode can be useful.

### CRSX Grammars / PG Files

A CRSX Grammar is defined with the PG format.  This format is describing the grammar of a language in a way that can (and does) generate a parser that maps the specified lexical grammar into the specified CRSX term syntax that can then be rewritten.

### Native Rewriting

The main feature of this system is that the rewriting rules in CRSX needn't be written directly on the CRSX terms - instead they can be written on the native language, ie. the format recognized by the PG grammar.  This native form can be augmented with CRSX meta-variables and escapes back into CRSX.  The advantage is that the rewriting rules are much easier (and more concise!) for a human to read and for a human to write in the first place.

The advantage is much clearer with a larger example, but this tutorial first looks at it for Text Mode because this is a built in grammar that is already in the crsx package.

You specify that you are using a native grammar - and thus can inline native syntax into your rules, using the CRSX command $CheckGrammar, in our case:

    $CheckGrammar['net.sf.crsx.text.Text'] ;

### CRSX Include

Like most programming languages, you can include/import another file so that you can call its functions.  
In CRSX, we do this with the CRSX command $Use, in our case:

    $Use["net/sf/crsx/text/Text.crs"];

## Family.crs

### Person sort

The person sort is fairly strightforward.  A person who I am related to is either me, or someone related to me either directly or indirectly.

    Person ::=( Me ;
                Husband[Person] ; Wife[Person] ;
                Father[Person] ; Mother[Person] ;
                Son[Person] ; Daughter[Person] ;
                Brother[Person] ; Sister[Person] ;
                Friend[Person] ; );

### Printing out the relationship

We print out the relationship as a string - as text - using this function:

    // Return the string describing this person's
    // relationship to me
    Relationship[Person] :: Text;

The Relationship function takes an argument of sort Person and returns Text - a sort defined by the CRSX Text Mode module.

In our sample program, we do this via use of native syntax.  As you might have already imagined, native syntax for text looks like text and not like a CRSX term tree - but the underlying term tree looks like a bunch of cons cells that join together text sub-trees.

### Grammar Prefix

The character that tells CRSX we are about to escape into a native syntax is the percent character "%".  After that character, we need to tell it which syntax we're about to use - since it's often very useful to be using at least two - one for source language and one for target language.

Inside the PG file, the Text grammar defines its prefix as "n" - therefore we escape into its native syntax with the prefix 'n'.

    prefix n

[Advanced: This prefix is followed by the grammar nonterminal we are escaping into but in this case the default is for "Text" which is what we always want so we'll just use 'n'.]

### Basic use

How am I related to myself?  I'm just me of course!  So if Relationship is called on Me, then I just want to output the string "Me."  I could write the full CRSX terms for that, but it's much more human-readable and human-writable to just write the string.  As we mentioned I'll be prefixing it with "%n".  Here's the line of code:

    Relationship[Me] → %n⟪Me.⟫;

The pattern of the rule (the left side) is pretty clear.  The right side is the escape to native syntax.  You can think of this a a preprocessor directive that turns into the relevant CRSX terms before your rule file is processed.  But it reads much easier.

### Other relationships

What if it's not just me?  Well, then the outer relationship will end up being the last relationship on the text string.  For example, Brother[Friend[Me]] is my friend's brother.  So I can build up this string from the end to the beginning while stripping off relationships from the outside toward the inside.

The outer relationship will be last and special because it needs a period at the end:

    Relationship[Husband[#person]] → Relationship1[#person, %n⟪husband.⟫];
    Relationship[Wife[#person]] → Relationship1[#person, %n⟪wife.⟫];
    Relationship[Father[#person]] → Relationship1[#person, %n⟪father.⟫];
    Relationship[Mother[#person]] → Relationship1[#person, %n⟪mother.⟫];
    Relationship[Son[#person]] → Relationship1[#person, %n⟪son.⟫];
    Relationship[Daughter[#person]] → Relationship1[#person, %n⟪daughter.⟫];
    Relationship[Brother[#person]] → Relationship1[#person, %n⟪brother.⟫];
    Relationship[Sister[#person]] → Relationship1[#person, %n⟪sister.⟫];
    Relationship[Friend[#person]] → Relationship1[#person, %n⟪friend.⟫];

These all then use the helper function for any relation that isn't the first one, and thus doesn't need to add the period but does need to add an apostrophe and the letter 's':

    Relationship1[Person, Text] :: Text;

This helper function takes the remaining part of the relationship and the so-far built up string from the end, and returns the full string.

### Escaping from native syntax

So what if this helper function is passes a person that is just Me?  Then I'm basically done - the string built up so far describes how the person relates to me - I just need to mention that (base case) and then I'm done.  So I want to concatanate the string "My " together with the built up description string.

By now, we now how to write a string directly in text mode - using the prefix.  We also know how to directly just return the string passed in - match it with a meta-variable beginning with "#" and use that in the contractum.  But how do I do both - how do I use a meta-variable in the native syntax?  I can escape back into CRSX syntax:

    Relationship1[Me, #] → %n⟪My « # »⟫ ;

One thing to note in the pattern is that since the argument is obvious I haven't named it --- which is to say that I have named it with the empty string --- and thus the meta-variable is just "#".  While this would be frowned in most languages, it is quite common in rewritting groups and in CRSX in particular.

In the contractum, we escape into native syntax for Text mode and inside that syntax we escape into CRSX syntax and then use the meta-variable.  If we hadn't re-escaped back then the hash "#" would have just been a text character.

As you can see, to escape back into CRSX we used these special unicode code points:

    «  »

### Finish the program

That's the new content for this tutorial.  The full help function looks like this:

    Relationship1[Person, Text] :: Text;
    Relationship1[Me, #] → %n⟪My « # »⟫ ;
    Relationship1[Husband[#person], #] → Relationship1[#person, %n⟪husband's « # »⟫];
    Relationship1[Wife[#person], #] → Relationship1[#person, %n⟪wife's « # »⟫];
    Relationship1[Father[#person], #] → Relationship1[#person, %n⟪father's « # »⟫];
    Relationship1[Mother[#person], #] → Relationship1[#person, %n⟪mother's « # »⟫];
    Relationship1[Son[#person], #] → Relationship1[#person, %n⟪son's « # »⟫];
    Relationship1[Daughter[#person], #] → Relationship1[#person, %n⟪daughter's « # »⟫];
    Relationship1[Brother[#person], #] → Relationship1[#person, %n⟪brother's « # »⟫];
    Relationship1[Sister[#person], #] → Relationship1[#person, %n⟪sister's « # »⟫];
    Relationship1[Friend[#person], #] → Relationship1[#person, %n⟪friend's « # »⟫];

# Running

Running the program works as expected:

    /crsx/samples/family$ ./family term="Relationship[Brother[Friend[Sister[Me]]]]"
    My sister's friend's brother.

# Debugging

The debugging trace does not serialize CRSX terms back into native syntax.  Therefore, debugging will show you what's really going on under the covers.

That statement was true for any other grammar - but before you go try it out on this sample, it's only half-true here (which is quite confusing) because Text Mode is somewhat built-in and printing out every Term would be even more confusing.

In this case, it includes intermediate state AsText[] terms, but also $TextCons[] cons cells and $TextNil terminators.

