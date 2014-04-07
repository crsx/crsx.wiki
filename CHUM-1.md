### CRSX and HACS User Meetup 1

The first meetup is at the [IBM Watson Research Center in Yorktown Heights, NY](http://www.research.ibm.com/labs/watson/visitor.shtml) on April 2nd 2014. Register by sending an [email](mailto:villard@us.ibm.com) indicating your name.

The agenda is:

* 10am-11:30am: Talk from Kristoffer H. Rose. (Room: 30-019B)

  **Shifting Attribute Grammars to Higher Order Rewriting**

  Kristoffer H. Rose, Two Sigma Labs

  **Abstract:** We demonstrate core higher-order attribute contraction schemes (Core HACS), a formal system for higher-order rewriting extended with attributes as used in attribute grammars. We explain how the published HACS compiler generation language translates into Core HACS, and discuss the properties of the class of generated systems. 

* 11:30am-1pm : Lunch with extended group of people. Location:  http://www.okinawayorktownheights.com
* 1pm-3pm     : Open discussion. Possible topics: (Room: 30-217D)
 * How to make HACS less syntax heavy?
 * Antlr v4 and HACS: how are they related?
 * Near-term HACS work direction
 * Future of CRSX/HACS plugin?

### Summary

The schedule was reversed: we started with discussions of HACS and CRSX. The following issues were discussed:
* We need a smoke test for CRSX, which should include a test that HACS builds.
* CRSX and HACS should be separate projects: this will be designed and executed starting in late April.
* PG should be retired. This means that we need an easy way to build terms in stock parser generators in both C and Java, and HACS's CookPG stage needs to be updated to use it.
* [crsx.org](http://crsx.org) is now under control of a CRSX participant.  We should consider renaming the CRSX packages to org.crsx.* (the HACS packages currently under rewriting will do this).


Kris gave his presentation, which can be found [on SourceForge](http://crsx.cvs.sourceforge.net/viewvc/crsx/crsx-doc/Watson-chum1-2014/formal-explanation-present.pdf?revision=1.1).