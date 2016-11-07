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

## Analysis
Draw conclusions - Answer the model question (May influence the choice of method in Experimentation)

* Evaluate alternative decisions
  * Report solution from optimisation
  * Produce trade-off curve between objectives / Exclude dominated solutions
  * Identify context-specific solutions
  * Identify opportunities/vulnerabilities
  * Assess robustness [Herman et al. 2015](http://dx.doi.org/10.1061/(ASCE)WR.1943-5452.0000509)
    * Multivariate thresholds
    * Assess regret - cost of choosing incorrectly; good in some situations, bad in others
      * Chosen solution vs best solution in prevailing state of the world
      * Chosen solution in prevailing state of the world vs expected performance
    * Satisfice / Assess adequacy ; good in all feasible situations
      * Domain criterion - volume of uncertain factor space in which a solution meets requirements
      * Quantify uncertainty horizon - how far assumptions can change before system fails
      * Robust regions visualisation
* Identify patterns
    * How does output respond to input
    * Areas of parameter space with different behaviour
    * Analytical methods
      * Identify influential factors
      * Regression-based approach?
    * Multidimensional visualisation (this is quite a large overarching practice)
      * Visually testing hypotheses
      * Heatmaps
      * Arrays of charts

* Identify influential factors
  * Factor prioritisation / Ranking factors based on sensitivity
  * Variance-based sensitivity analysis
  * Derivative-based sensitivity analysis
    * Local one-at-a-time
  * Random forest variable importance
  * Factors causing failure
    * Identify values of factors influencing outcomes  / Factor mapping
* Identify values of factors influencing outcomes  / Factor mapping
    * Sensitivity across space, e.g. DELSA ([Rakovec et al. 2014](http://dx.doi.org/10.1002/2013WR014063))
    * Scenario discovery ([Bryant & Lempert 2010](http://dx.doi.org/10.1016/j.techfore.2009.08.002))
    * Robust regions visualisation

* Quantify uncertainty
  * Use a model with probabilistic inputs
    * Bayesian networks
    * Error propagation equations, Stochastic Differential Equations?
  * Repeat model runs with different input values
    * Use a surrogate / meta-model

## Communication of results
* Purpose: 
  * communication with stakeholders regarding results (rather than in [[Planning]], e.g. problem definition, or [[Support]], e.g. how to use model)
  * being clear and concise; 
  * achieve meaningful uptake of results, influencing decision or changing understanding


* Tailor communication to audience
  * Avoid jargon or technical language
  * Structured audience analysis (Hall et al. 2014)

* Communicate mental picture of whole system
  * Use images, visual aids

* Communicate pathways to result
    * Involve stakeholders from beginning of project
    * Involve stakeholders in collection of new data.

* Be transparent about model
* Focus on problem, not model

* Information hiding

* **TODO** add missing practices from [Hall et al. 2014](http://dx.doi.org/10.1016/j.envsoft.2014.01.007)
* **TODO** add missing practices from Kelleher and Wagner 2011

### Preparing background knowledge
* Clarify terms and concepts
  * Illustrate with examples
  * Illustrate with non-examples
  * Seek feedback regarding understanding of terms
* Teach basic understanding
    * Do more to educate stakeholders about underlying physics, with animations, demonstrations, etc. when appropriate
    * mass conservation

### Coping with acceptance of model results
* Handle dissonance with pre-existing knowledge
    * Acknowledge different system view
    * Framing of uncertainty
* Establish trust in model and results
    * Demonstrate ability to reproduce some simple observations (possible overlap with [[Support]])
    * Do stakeholders trust data from a given source.

* Framing of uncertainty (paper with subpatterns in progress - see Joseph)
   * Express model scope
   * [[Discuss model limitations]]
   * Allow end-users to form their own opinion - about results, about underlying assumptions

