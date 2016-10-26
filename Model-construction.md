Patterns related to how models are constructed
* Physics-based models and methods that are computational
* Software related selection, platform design, and tech stack 

## Data collection

## Construction

What is the purpose of the model?  Who is the audience.
   e.g. scientific understanding, operational predictions, social learning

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
Guideline:

Put information describing your practice into the suggested template below.
If you find that an element in the template does not capture an important aspect of your practice, please fill-in and describe that element separately - use "comments" sparingly.
Template:

Possible practice:

Put information describing your practice into the suggested template below.
If you find that an element in the template does not capture an important aspect of your practice, please fill-in and describe that element separately - use "comments" sparingly.
*************************************************************
What: Address model non-uniqueness

Also known as: equifinality, mathematically under-determined and ill-posed 

When: when there is a need to get the answer for the "right" reasons

Context: representing uncertainty, interpretation of model results and limitations

Steps or phases in modelling when used:  early prior to calibration, when new data can be collected, representing uncertainty in final model(s) 

How: articulate steps in the practice - see sub-patterns below

Why: why this practice is useful in the particular context:  future data collection/efficiency of monitoring dollars

In what situations should you NOT use?  in heuristic models, some interpretive models, models with no observations available

Things that go wrong:  analysis can be incomplete because does not poll the representative uncertainty

References and Resources  Beven (2009)

Optional Comments

_________________________________
Sub-patterns/practices

What: Address model non-uniqueness/calculate parameter identification using SVD

Also known as: equifinality, mathematically under-determined and ill-posed 

When: when there is a need to get the answer for the "right" reasons; easy extension when a model is already hooked up to parameter estimation framework; when model forward runtime is fast

Context: representing uncertainty, interpretation of model results and limitations

Steps or phases in modelling when used:  early prior to calibration, when new data can be collected, at end to explain uncertainty in final model(s) 

How: articulate steps in the practice - 1) calculate Jacobian matrix, 2) run software utility, plot graph:  e.g., see Doherty and Hunt (2009) and Doherty et al. (2010), PEST utility GENLINPRED

Why: why this practice is useful in the particular context:  future data collection/efficiency of monitoring dollars; helps to explain to others what is known (via observations) and what is not

In what situations should you NOT use?  in heuristic models, some interpretive models, models with no observations available

Things that go wrong:  Because the cutoff of signal to noise is qualitative the result may not be representative of system

References and Resources:  Doherty and Hunt (2009), comment by Hill (2010), response by Doherty and Hunt (2009), Doherty et al. (2010)

Optional Comments

*********************************************
Subpattern-  Other parameter identification

[[Parameter identification]] - draft subpatterns from Environmental Modelling & Software draft Introductory Overview

## Uncertainty (Verification and Validation)
 * Spirit of true disclosure / honest
 * Build confidence
 * Walk through the model
 * Get legal status
 * need more - see Anderson-Woessner-Hunt (2015) Chapter 10?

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