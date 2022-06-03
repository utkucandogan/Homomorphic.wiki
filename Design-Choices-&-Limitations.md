For an array with n elements, there are n!/((n/2)!^2) different subsets to be considered. For large array sizes, this value increases really fast. Due to the limitations in hardware memory, it may not be feasible to keep all calculated values in the memory. This forced me to use a encrypt-decrypt-calculate loop.

When a program is compiled under Microsoft EVA, values for global variables does not change. Since we need to look for every possible subsets, we need a way to indicate the current subset that we are observing. Thus, we had to recompile our program for every loop iteration. Since return values for compilation is used for for encryption, we also had to re-encrypt the values.

In our current model, server uses a deterministic index for subset identification. If we do not want Trusted Third Party to know the solution, we can shuffle the deterministic index in order hide the result.

An alternative solution model for the problem may consists of determining the subsets on client-side and delegating the subset to server. This will solve the problem of re-encryption but also gives workload to client as well.