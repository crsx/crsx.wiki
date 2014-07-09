This page tracks the list of possible performance enhancement.

# Compile Time 

* Compile-time meta-substitution
* Closure
* Contractum inlining 

# Runtime 

* Free Variables – (compressed?) bit set. Union – Constant Time & Memory 
* FreeVariables – Approximation. Union – Constant Time & Memory
* Count number of variable uses to interrupt substitution early
* Local hash code computation during meta-substitution and construction
* String Table Optimizations – Static Interning, etc.
* Share constant terms / CSE for constant terms
* Memoization
* Code Cleanup – Less ref-counting, etc.
