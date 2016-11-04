Patterns related to how models are constructed. Delivers on a plan, converting design into a complete model, ready for use.

* Physics-based models and methods that are computational
* Software related selection, platform design, and tech stack 

* Follow an existing methodology
  * Soft systems methodology
* Mixed methods

## Data collection

* Identifying data requirements
  * Identifying data quality requirements
  * Identifying temporal and spatial scope requirements
* Cataloguing data
  * What is the quality of the data?
  * Identify constraints on the data
* Obtaining data
* Data sources:
  * Qualitative data
  * Quantitative data
  * Established theory about values of variables
  * Existing models
  * Published studies
  * Expert opinion
* Addressing gaps between available and needed data
  * Interpolation
* Addressing data privacy or sensitivity issues
* Transforming data
  * Upscaling
  * Downscaling

## Construction
Convert model design into functioning model

* Context:
 * What is the purpose of the model?  Who is the audience.
   * e.g. scientific understanding, operational predictions, social learning **TODO** see [[Planning]]
   * Choose spatial and temporal scale **TODO** Not sure this belongs here?
   * Determine tolerable uncertainty
   * Determine level of detail of representation of variables
 * System entities and relationships
 * Data available
 * Resources available
 * Understanding of existing theory and models

* Apply an existing generic model
* Adapt a model from a similar system
* Construct a new model
  * Use existing scientific knowledge
  * Propose new hypotheses
  * Use multiple theories

* Choose a model family (Kelly et al. 2013, Jakeman et al. 2006)
  * Choose ... Differential equations / system dynamics
  * Conceptual models
   * Bayesian networks
   * Compartmental models
  * Stochastic
    * Markov chains
  * Agent-based modelling
  * Rule-based models
  * Empirical/statistical models
  * Dynamic models
  * Spatial models

* Plan how limitations and assumptions of a model will be managed
* Plan accessibility and usability of the model/interface
* Set up model use constraints
  * Assign intellectual property rights
  * Determine licensing

* Design model architecture

* Make it reusable
  * Granularity:  Break large models into "process components"
  * Provide model/process components with a standard interface that supports self-description and model control
  * Check compatibility / interfaces
  * Map the ontology
  * Compare epistemology perspectives (?)

* Make a predictive model
 * Design-for-purpose
 * Encapsulate knowledge

* Make an interpretive model
 * Gamify
 * Make-it-accessible/Dumb-down
  * Leave out the numbers
 * Walk through the model

## Software design and implementation
 * Modularity
 * Object-orientation
 * Functional programming/Workflow/Plug-n-play

* Reduce run time
 * Parallelisation
 * Model simplification

## Calibration
 * need to add more - see Anderson-Woessner-Hunt (2015) Chapter 9?

* Use theory or expert advice to supplement or substitute for inadequate data
* Quantify parameter uncertainty

*************************************************************
<details>
<summary>What: Address model non-uniqueness</summary>
<p>
* Also known as: equifinality, mathematically under-determined and ill-posed 
* When: when there is a need to get the answer for the "right" reasons
* Context: representing uncertainty, interpretation of model results and limitations
* Steps or phases in modelling when used:  early prior to calibration, when new data can be collected, representing uncertainty in final model(s) 
* How: see sub-patterns below
* Why this practice is useful in the particular context:  future data collection/efficiency of monitoring dollars
* In what situations should you NOT use?  in heuristic models, some interpretive models, models with no observations available
* Things that go wrong:  analysis can be incomplete because does not poll the representative uncertainty
* References and Resources:  Beven (2009)
* Optional Comments
</p></details>

_________________________________
Sub-patterns/practices

<details>
<summary>What: Address model non-uniqueness/calculate parameter identification using SVD</summary>
<p>
* Also known as: equifinality, mathematically under-determined and ill-posed 
* When: when there is a need to get the answer for the "right" reasons; easy extension when a model is already hooked up to parameter estimation framework; when model forward runtime is fast
* Context: representing uncertainty, interpretation of model results and limitations
* Steps or phases in modelling when used:  early prior to calibration, when new data can be collected, at end to explain uncertainty in final model(s) 
* How: articulate steps in the practice - 1) calculate Jacobian matrix, 2) run software utility, plot graph:  e.g., see Doherty and Hunt (2009) and Doherty et al. (2010), PEST utility GENLINPRED
* Why this practice is useful in the particular context:  future data collection/efficiency of monitoring dollars; helps to explain to others what is known (via observations) and what is not
* In what situations should you NOT use?  in heuristic models, some interpretive models, models with no observations available
* Things that go wrong:  Because the cutoff of signal to noise is qualitative the result may not be representative of system
* References and Resources:  Doherty and Hunt (2009), comment by Hill (2010), response by Doherty and Hunt (2009), Doherty et al. (2010)
* Optional Comments
</p></details>

*********************************************
Subpattern-  Other parameter identification

[[Parameter identification]] - draft subpatterns from Environmental Modelling & Software draft Introductory Overview

## Uncertainty (Verification and Validation)
 * Justify use of the model
  * Emphasise contribution if model is wrong
    * [[Use exploratory modelling]]
      * Demonstrate robustness of recommendation
    * Make an interpretive model
  * Be honest about maturity/limitations / Spirit of true disclosure
  * Communicate strength of support
  * Communicate uncertainty
  * Build confidence
    * Walk through the model
    * Be explicit about what makes a model adequate / Limit the scope
     * Focus on important output variables
     * Specify fitness for purpose criteria ([Haasnoot et al. 2014](http://dx.doi.org/10.1016/j.envsoft.2014.05.020), [Parker 2009](http://dx.doi.org/10.1111/j.1467-8349.2009.00180.x))
  * Get legal status
  * **TODO**: relates to uncertainty framing
 * Input validation
   * Restrict inputs in the interface
   * Check robustness to extreme values
 * Making model tests systematic
  * Collect tests for new components
 * Evaluate model performance
   * Use a statistical framework
   * Use multiple criteria
     * Multi-objective
     * Pattern oriented modelling (Grimm)
   * Quantitative performance measures ([Bennett et al. 2013](http://dx.doi.org/10.1016/j.envsoft.2012.09.011))
     * **TODO**: add distinctions from Bennett et al. 2013
     * Check historical accuracy / replicative validity (Zeigler et al. 2000)
     * Check predictive accuracy - ability to generate results that are later shown to be accurate (Zeigler et al. 2000)
     * Checking model behaviour / structural validity (Zeigler et al. 2000)
       * Check behaviour against simple cases
       * Check behaviour against existing models
       * Check behaviour of variables one-at-a-time
       * Check whether sensitivities match expectation
   * Qualitative model evaluation
     * Domain experts review model logic
 * **TODO** need more - see Anderson-Woessner-Hunt (2015) Chapter 10?


#Unclassified notes - need to be placed within steps

## Communication with stakeholders
 * mass conservation
 * demonstrate ability to reproduce some simple observations
 * Involve stakeholders in collection of new data.
 * Issues of trust:   Do stakeholders trust data from a given source.
 * Do more to educate stakeholders about underlying physics, with animations, demonstrations, etc. when appropriate
 * Information hiding

## Best practices to support reusability and composability
 * object-oriented;  model as an object with standard interface
 * version control
 * standardized metadata
 * standard interface (API) for self description and fine-grained control
 * Issue: code lives longer than expected — e.g. ModFlow, sometime legal reasons; young people learning Fortran, COBOL, etc.
 * quick and dirty vs. lasting code development;  craftsmanship
 * model developers vs. model users
 * appropriate scale, and physics
 * Define the term "model": computational, stepping in time, advancing state variables
 * What to do if you have limited resources.
 * Incremental addition of processes, KISS
 * Keep it simple, but keep it physically realistic  — (not cellular automata)
 * Simplify as much as possible, but no more.
 * Don’t throw “baby out with the bath water”
 * Our work is constrained by laws of physics, e.g. conservation laws (maybe different than ecology)