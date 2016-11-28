* What: Identify values of variables that affect outcomes
* Also known as: factor mapping, scenario discovery
* When: 
 * Purpose:
    * Identify the values of variables that achieve specific outcomes
 * Context:
    * Existing parameterised model with factors that can be varied, potentially qualitative
 * Step: [[Application#analysis]]
* How:
  * Multiple methods, depending on characteristics. **TODO** sub-practices?
     * If there are pre-specified outcomes of interest or the output is categorical, then this is a classification task. If the output is quantitative, this is a regression task.
     * If the variables are categorical
     * **TODO** ([Lempert et al. 2008](http://www.rand.org/content/dam/rand/pubs/working_papers/2008/RAND_WR557.pdf))
       * Bump-hunting, e.g. PRIM ([Bryant and Lempert, 2010](http://dx.doi.org/10.1016/j.techfore.2009.08.002))
       * Classification, e.g. Classification and Regression trees (CART)
     * [Decision tree learning](https://en.wikipedia.org/wiki/Decision_tree_learning)
  * Interpretation is influenced by the variables and outputs used
    * When the variables are external uncertainties and the output is success or failure, then the values of variables achieving failure represent potential vulnerabilities. 
    * When the variables are management options and the outputs are performance measures, then the values of variables identify combinations of management options that achieve different ranges of performance. How the ranges of performance are split and management options are selected depends on the algorithm. In contrast, optimisation methods would focus on extreme performance (either best or worst).
* Why: why this practice is useful in the particular context
* In what situations should you NOT use?
   * When the focus is on the uncertainty in variables rather than the specific values of variables, it might be more appropriate to [[Compare contribution of variables to uncertainty]]. However, in some cases, this method might be used to achieve both purposes at once.
   * When the focus is on identifying an extreme result (e.g. best management option), optimisation methods are better suited. Robust optimisation might be used if more than one result can be obtained for a given input.
* Things that go wrong
* References and Resources
* Optional Comments