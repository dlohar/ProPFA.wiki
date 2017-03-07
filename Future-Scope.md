Welcome to the ProPFA wiki!

### Following are the features and programming modifications for ProPFA.

1. **Handling complex data structures:** Functions can be handled very easily. A preprocessing can be done on the input program which replaces the body of the function inside the main program thus making it one single main function. For arrays, pointers and structures we need to figure out the output behavior of Frama-C and change the parser accordingly. This only works for loops whose invariants are not generated as YARA does not handle complex data structures.
2. **Smart handling of loops with assertions:** Even if the assertion is inside the loop, we can try to generate the invariant. If generated, it is guaranteed that the assertion inside the loop never fails. Hence, for such cases, we can simply generate the invariant and compute the reliability. The over-approximation involved needs to be added as well.  
3. **Reduce the no. of variables for LattE:** This can be done by checking the generated WP and considering only those variables that are used in the WP.
4. **Automatically estimate discretizing factors.** 

### Following features are already implemented and are being tested.
1. **Probabilistic ProPFA:** This version assumes probability values for arithmetic and logical operations as well.
2. **Discretizing the distributions of input variables:** This version automatically generates the latte input file given the distribution, maximum and minimum range and discretization factor.
3. **User friendly interface:** Adding help and giving arguments directly using command line arguments.

### Following are the improvements that can be done for YARA.
1. **Handling complex data structures.**
2. **Handling other complex distributions:** This can be done using Dempster Shafer arithmetic [1, 2, 3]. The dependency of input variables can also be handled [4]. There are few available DSI tool boxes [5] that can be directly utilized.

### References
[1] Adje, Assale and Bouissou, Olivier and Goubault-Larrecq, Jean and Goubault, Eric and Putot, Sylvie, "_Static analysis of programs with imprecise probabilistic inputs_", Working Conference on Verified Software: Theories, Tools, and Experiments, 2013.

[2] Bouissou, Olivier, et al., "_A generalization of p-boxes to affine arithmetic_", Journal of Computing, 2012.

[3] Bouissou, Olivier, et al., "_Uncertainty Propagation Using Probabilistic Affine Forms and Concentration of Measure Inequalities_", International Conference on Tools and Algorithms for the Construction and Analysis of Systems, 2016.

[4] Berleant, Daniel and Goodman-Strauss, Chaim, "_Bounding the results of arithmetic operations on random variables of unknown dependency using intervals_", Journal on Reliable Computing, 1998.

[5] Auer, Ekaterina, et al., "_A verified matlab toolbox for the dempster-shafer theory_", Workshop on the Theory of Belief Functions, 2010.
