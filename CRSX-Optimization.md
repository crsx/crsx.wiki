This page tracks the list of possible optimization.

# Compile Time 

* ~~Closure conversion~~ (done)
* Inlining 
* Record to Abstract type
* Strict evaluation (partially done)
* eta-reduction 
* unboxing
* fusion
* partial evaluation

# Runtime 

* Free Variables – lazy? Director string? (http://www.lsv.ens-cachan.fr/Publis/PAPERS/PDF/sinot-jlc05.pdf)
* Count number of variable uses to interrupt substitution early
* Incremental hash code computation during meta-substitution and construction
* ~~String Table Optimizations – Static Interning, etc.~~ (done)
* ~~Share constant terms~~ (done)
* Term dictionary (for increased sharing) 
* CSE
* Memorization
* Decouple properties from terms