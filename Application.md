* running the model with various settings and analysing the generated output
* discussion centred on conceptual models

## Experimentation
* Definition of scenarios
  * Balancing plausibility and breadth of uncertainty
    * Under-constrain to sweep in possible vulnerabilities
    * Give less influence to extreme scenarios
  * Definition of states of the world
    * Prespecified scenarios
      * **TODO** needs to reflect scenario literature
    * Construct scenarios from factors
      * Define factors
        * Identify key factors
        * Sample many
      * Select combinations of factors
        * Random sample of factors over non-informative priors
        * Random sample from probability distributions
        * Sampling outward from reference state
          * Info-gap
          * Cross-over point scenarios
      * Check consistency of factor combinations
  * Definition of decision alternatives / management options
    * Use pre-specified decision alternatives
    * Draw a random sample of management options
    * Search for management options
      * Single objective optimisation
      * Multi-objective optimisation
      * Define structure of management options **TODO** Examples in [Herman et al. 2015](http://dx.doi.org/10.1061/(ASCE)WR.1943-5452.0000509)
  * Quantification of scenarios
* Specify parameter values
  * Use parameter values from parameter estimation (may include parameter uncertainty)
  * Define parameter space to explore

* Draw a random sample (efficiently)
    * Latin hypercube
    * Constrained walking
* How many runs are needed in a random sample?
  * Minimum number of samples required for statistically representative sample
  * Design of experiments - samples required to estimate main and specified interaction effects

* Quantify uncertainty
  * Use a model with probabilistic inputs
    * Bayesian networks
    * Error propagation equations, Stochastic Differential Equations?
  * Repeat model runs with different input values
    * Use a surrogate / meta-model

## Analysis
(Maybe influence the choice of method in Experimentation)

* Recommend decisions
  * Report solution from optimisation
  * Produce trade-off curve
  * Identify context-specific solutions
  * Identify opportunities/vulnerabilities
* Draw conclusions
  * Identify patterns
    * Analytical methods
      * Identify influential factors
      * Regression-based approach?
    * Multidimensional visualisation (this is quite a large overarching category)
      * Visually testing hypotheses
      * Heatmaps
      * Arrays of charts
  * Assess robustness [Herman et al. 2015](http://dx.doi.org/10.1061/(ASCE)WR.1943-5452.0000509)
    * Multivariate thresholds
    * Assess regret - cost of choosing incorrectly
      * Chosen solution vs best solution in prevailing state of the world
      * Chosen solution in prevailing state of the world vs expected performance
    * Satisfice / Assess adequacy
      * Domain criterion - volume of uncertain factor space in which a solution meets requirements
      * Quantify uncertainty horizon - how far assumptions can change before system fails
      * Robust regions visualisation

* Identify influential factors
  * Factor prioritisation / Ranking factors based on sensitivity
  * Variance-based sensitivity analysis
  * Derivative-based sensitivity analysis
    * Local one-at-a-time
  * Random forest variable importance
  * Factors causing failure
    * Scenario discovery ([Bryant & Lempert 2010](10.1016/j.techfore.2009.08.002))
    * Robust regions visualisation
* Identify values of factors influencing outcomes  / Factor mapping

## Communication of results
 * Framing of uncertainty (paper with subpatterns in progress - see Joseph)
   * Allow end-users to form their own opinion - about results, about underlying assumptions
