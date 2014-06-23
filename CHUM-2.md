The second CRSX & HACS User Meetup will be **Wednesday, June 25, 2014**, at [Two Sigma](http://twosigma.com) in New York, from 10am until 4pm.

Two Sigma is at [100 Avenue of the Americas](http://goo.gl/maps/0YKQ9), easily reached by New York City Subway line 1, A, C, and E, all to the _Canal Street_ station.

## Registration

You must register by sending an e-mail to [Kris](Kris), who will then provide details of how to get in.

## Agenda

### 10am-12pm: CRSX Evolution

Session dedicated to the development of the base CRSX language and tools.

* 10.00am. Morris Matsa (IBM): On recent performance improvement and _brainstorm_ on future performance improvements in CRSX 3.1.
* 10.30am. **Discussion:** Process for _decision procedure_ and _smoke testing_ of new language features, extensions, and consistency across supported platforms.
* 11.00am. **Hackathon:** Clean up current github repository and establish development cycle.
* 11.30am. **Discussion:** Core CRSX.

### 12pm-1pm: Lunch

### 1pm-2pm: Talks.

Talks on theoretical subjects with strong relation to compiler generation and higher order rewriting.

* 1.00pm: Antonis Stampoulis (MIT CSAIL), joint with Adam Chlipala (MIT CSAIL): _The Makam metalanguage: Reducing the cost of experimentation in programming languages research._ We present Makam, a metalanguage that aims to help programming language researchers prototype their ideas quickly. Makam is a logic programming language based on λProlog that allows users to write declarative executable specifications of type systems, translations between languages and other compilation phases. We have so far been successful in using Makam to model a number of substantial examples, like the type systems of OCaml, VeriML and Ur/Web, and the classic System F to Typed Assembly Language compilation procedure. Each one of these developments takes between 500 and 1000 lines of highly readable code. The core of Makam is small and conceptually clear, complimenting higher-order abstract syntax and higher-order unification with polymorphic typing, true higher-order predicates and staging. Taken together, this leads to a surprisingly expressive formalism, that
allows a number of design patterns to effectively deal with common language implementation challenges.

* 1.30pm. Kristoffer Rose (Two Sigma) & Jerome Simeon (IBM Research): _Io--A Calculus of Inputs and Outputs._ The "io" calculus is a novel very low level symbolic theoretic mechanism for describing data flows between inputs and outputs (also known as producers and consumers) in a way that we believe will permit precise reasoning about concurrency and complexity properties of data processing algorithms.

### 2pm-4pm: HACS Evolution

Session dedicated to the evolution and adoption of the HACS compiler generation frontend.

* 2.00pm. Kristoffer Rose (Two Sigma): The new HACS architecture, designed for compilation.
* 2.30pm. Lionel Villard (IBM): Transitional HACS talk and discussion.
* 3.00pm. **Discussion:** HACS Parser situation. Where are we with refactoring CRSX/PG or HACS/CookPG to generate C parsers? How about the lexer size ([Issue #7](https://github.com/crsx/crsx/issues/7)).
