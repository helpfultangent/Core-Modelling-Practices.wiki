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
 * [[Parameter identification]] - draft subpatterns from Environmental Modelling & Software draft Introductory Overview
 * need to add more - see Anderson-Woessner-Hunt (2015) Chapter 9?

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

