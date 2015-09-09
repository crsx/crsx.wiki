CHUM 4 is scheduled for September 8th 2015, at [IBM Watson Research Center in Yorktown Heights, NY](http://www.research.ibm.com/labs/watson/visitor.shtml).
# Agenda

## 10:00am-11am: Talks - Part 1 (Room 20-001)

* 10:00am. [HACS 1.1 - Changes Everything!](https://slack-files.com/T045CNLC5-F0AC64G13-3a2a0fd29b) (Kristoffer Rose)
* 10:30am. [Plank - a minimal base calculus for HACS and maybe Crsx4?](http://crsx.org/plank-present.pdf) (Kristoffer Rose)

## 11:00am-12pm: Talks - Part 2 (Room 20-001)

* 11:00am. [Automated Termination and Confluence Analysis of Rewrite Systems](https://files.slack.com/files-pri/T045CNLC5-F0ACRSLSZ/jnagele_chum4.pdf). ([Julian Nagele](http://cl-informatik.uibk.ac.at/jnagele/))

##12:00am-1:00pm Lunch

## 1:00pm-2pm: Talks - Part 3 (Room 40-100)

* 1pm-2pm. [Optimizing CRSX in CRSX](https://slack-files.com/T045CNLC5-F0AC68L3W-8e5e403891) [(with overlays)](https://slack-files.com/T045CNLC5-F0AC6HR4Z-7522724ec5). [(Maria Schett)](http://cl-informatik.uibk.ac.at/users/csag9385/)  

## 2pm-4pm. Open discussions (Room 40-100)

# Expected attendees (add your name):
* Kristoffer Rose (Two Sigma)
* Lionel Villard (IBM)
* Scott Boag (IBM)
* Morris Matsa (IBM)
* Maria Schett (University of Innsbruck)
* Julian Nagele (University of Innsbruck)
* Jose Cambronero (NYU)

# Summary

* **Specification**: we first talk about Maria's work on specification. The tree structure Maria's proposing sounds good to everyone. There is some discussions on whether it should be just another intermediate structure or part of the intermediate representation(s). No real conclusion but food for thought.
 
* **Environment**: We then had several discussions related to the environment:

    * Attributes vs Properties: for what I understand, HACS attributes correspond to CRSX static properties which could (or are) represented in CRSX as extra term values. These values are maps, attached to a data symbol. Kris proposed we do the same for CRSX 
    * The proposal to have map values in CRSX (as opposed as properties on term) seems to be accepted by everybody. Both CRSX and HACS would benefit from this change.
    * Kris proposed to separate the named properties from the variable properties at the CRSX source level. This is still a proposal at this point.
    * CRSX has map unification. Kris gave this example: {¬"hi"}F[#] → ... and {"hi":#1}F[#2] → ... Not clear if there is a formal description of map unification somewhere, and how hard is it. Are there any examples not including negation?

* **Formal CRSX**:

    * CRSX is mostly left-linear except for few cases:
        * variable property lookup: {x:#}F[x]
        * named property lookup: {#id:#}F[#id]
        * comparison: F[#, #]. In this case # is first evaluated and then compared using deep term equality. Not clear what happens when # is not NF.
    * Free variable occurrence in pattern: F[x.#] vs F[x.#[x]]. I don't remember this being implemented in the CRSX compiler but agree it should be as it's an important use case. I believe this feature is not used in practice as the same effect can be achieved in some cases by using $[FreeVariables

* **Open Collaboration**:

    * the goal is to keep a 2 weeks virtual meetup schedule on Friday morning. The next one is this coming Friday. Not everybody can attend but I'll do my best to take notes.
    * Kris asked for CRSX4 open tasks. I'll make a list for this coming Friday
