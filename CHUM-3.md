CHUM 3 is tentatively scheduled for May 20th, in Cambridge, MA.

Preliminary Agenda:

* HACS 1.1 - compiler generation using (almost) the notations of the Dragon Book, with demo! (Kris)
* CRSX 3.3 - report on core engine performance improvement (Morris/Lionel)
* CRSX 4.0 - towards CRSX implemented in CRSX (Lionel)
* General discussion
    * What is the relationship between HACS and CRSX4?
    * Parser plan: yes, we should have a single ANTLR framework that directly generates CRSX terms, but how...including: whatever framework we decide on should still allow multiple simultaneous parsers (this also relates to lexer states).
    * Dispatchifier plans: I believe that a precise definition of the "rule compiler input intermediate form", where all pattern matching decisions are serialized and include strict evaluation subfragments and reference count management, is the way to go. The goal is then to eventually self-host HACS/CRSX4 to generate directly to this form with no hand-written Java in between.