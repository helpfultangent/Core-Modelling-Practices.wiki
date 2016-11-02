
## Documentation

* Documenting model construction and use
 * Self-description

* User documentation
  * Describe interface
    * Include screenshots
  * Describe inputs and output along with sources of data
  * Incremental examples for training and credibility - [[Graded scenarios]]
  * Provide examples that reflect real scenarios
  * Provide guide to running the model
* Technical documentation
  * Justification of choice of modelling method (including how limitations are managed)
  * Document assumptions
  * Document rules and equations
  * Document variable definitions and codes (data dictionary)
  * Document calibration method and results
  * Document data sources, including references for theory
  * Use a standardized documentation template
    * ODD
    * SD-Doc
* Project report
  * Document assumptions, uncertainty and sensitivity analysis
  * Document scenarios and results
  * Include selected visualisations to highlight messages
  * Document regions in parameter space with different results

<details>
  <summary>What: Documentation First</summary><p>
* What: Write the documentation before the coding of the model begins
* Also known as: 
* When: 
  * purpose the modeller wants to achieve: a document for the coder(s) to work from
  * context: when the development of the code is split between two or more coders or the coder is not familiar with the processes to be represented in the model 
  * steps or phases in modelling when used: model formulation, model support
* How: 
  * Write the documentation describing the functions, inputs, equations etc. in sufficient detail that it can be coded
  * Circulate for comment addition etc. and also to see if the document is sufficiently complete
  * Begin coding the model and modify the documentation as needed during development if the model needs to depart from the original plan
  * Sections on testing are added after coding but what those sections might be can be planned before coding
* Why: There is actually some sort of documentation in place when the model is first completed.  As a means to involve others (with a modelling/technical bent) in the model specification.  As a means to describe to the coder what needs to be done. Force designers to fully consider detail of model rules.
* In what situations should you NOT use?: A very complete documentation before any coding can be off-putting to some if trying to engage others in the specification.  Some people work in a way that they need to work in the code first (these are modeller/coder as the same person) and then describe what they did and needing to write the documentation up front would be stifling for them.
* Things that go wrong: The documentation can get out of date as it becomes a dead document after the initial development is complete.  This might be remedied by inserting much of the documentation into the code as self-documenting tags etc. 
* References and Resources: 
* Optional Comments: Works particularly well for models (or parts of models) that are constrained in scope and need to fit with pre-existing components.
</p></details>

<details>
  <summary>What: Community Documentation</summary><p>
* What: Interested community of users able to access and update user documents.
* When:
 * When purpose: Dual purpose of community ownership/engagement and distribute workload.
 * When step: Documentation
 * When context: Model has wider level of interest. Particularly useful where the model is under continued modification and hence easy for documentation to become out of date.
* How:
 * Create community: canvass literature and clients
 * Select hosting tool
 * Appoint small steering group to take responsibility for managing community registration and privileges
 * Consider template and/or voting system to encourage better quality content and motivate contributors
* Why: Distributing workload. Different perspectives. Larger group of users with more expertise. Limits impact of staff turnover.
* Not use: Fixed model with limited user base.
* Things that go wrong: Variable quality of content, including conflicting or incorrect information. Steering group may be too passive, with bystander effect.
* References and Resources: Ane xample is stackoverflow documentation section.
* Comments: Also useful for description of the model even if the only user is the modeller. And for debugging.
</p></details>

## Evaluation

* Evaluation of the modelling process
  * Evaluation of stakeholder engagement
   * Evaluation of stakeholder inclusion
  * Evaluation of time and budget objectives
* Evaluate model usability and accessibility

<details>
  <summary>What: **Accessibility assessment by naive users**</summary><p>
* What: Pilot test with a group of potential users who have not been involved in the model planning or development.
* When step: Evaluation, when the model is complete but not finalised
* When purpose: Confirm that the model may be useful and used
* When context: Where there are multiple external users or clients for the model.
* How: Workshop with the model developer present, present scenarios as training/introduction, users play with model.
* Why: So that barriers to use are identified and corrected before release.
* Things that go wrong: If there is inadequate management of expectations, the new users may identify additional desired features, leading to scope creep, budget and deadline blowout.
* Comments: A similar process can be used to test the results of a model if reports are to be provided to interested parties.
</p></details>



## Monitoring and Maintenance

* Design a process for updating data
* Ensure model is sufficiently easy to adapt
* Determine future model ownership / plan for succession and continuity to maintain knowledge base
* Planning future model revisions
  * Identifying possible future changes
    * What might stay the same?
  * Identifying potential value of future changes
    * Data acquisition planning

