# Key points about patterns

 * A pattern describes how a practice is a possible solution to a commonly encountered problem in a context
 * A practice becomes transferable when it is accompanied by the reasons why it is useful in specific contexts
 * Identifying a practice and its pattern is not enough - the domain expert needs to agree that it is a pattern, and it is worth highlighting
 * All practices are worth listing, but only  important practices (for the modeler) need to be fully described
 * Identifying "obvious" practices is still interesting because they are not obvious to everyone
 * Explicating why a practice was considered a good idea is a key contribution of our work
 * Practices might apply in contexts of different level of abstraction
   * Practices that are at different levels of abstraction should all still be identified - they will form a hierarchy/network
   * The purpose of a practice is often a practice itself
   * Practices exist that have the purpose of identifying the use of other practices
   * One way of representing the relationship between patterns hierarchically is to nest the patterns if they the lower level pattern is part of the implementation of the higher level, i.e. the decision to implement the high level practice is part of the context for using the low level practice. Patterns are siblings if they are separate steps within the implementation, i.e. they share the same high level practice within the context. If there are alternative ways of implementing a step within a pattern, the commonality between them is described as a practice of its own. The separate steps differ in their context in that one is usually a precursor for the other. This nesting is represented by ordering the steps. The result of this hierarchical nesting is an ordered set of practices nested at multiple levels of abstraction. Not all patterns may fit this approach, practices may appear at multiple places in the tree, and multiple nestings may be possible.
   * Narrowing down a set of patterns based on context can be seen as a hierarchical filtering based on context. A practice may therefore be reached through more than one hierarchy of filters
  * To make patterns useful, we need to avoid information overload. It's important to structure the patterns to make the learning curve easier. There is no single right way of structuring the patterns, so this is just one way.

**TODO**: add Sondoss' pattern FAQ to the wiki

# Pattern-related resources
* [FAQ](http://g.oswego.edu/dl/pd-FAQ/pd-FAQ.html)
* [Hillside group homepage on resources regarding software patterns](http://www.hillside.net/patterns/)
* ​[Open directory links related to patterns](http://www.dmoz.org/Computers/Programming/Methodologies/Patterns_and_Anti-Patterns/)

# Examples of pattern catalogs
* [ui-patterns​](http://ui-patterns.com/): Patterns for computer user interfaces,​ grouped by theme​
* [Portland Pattern Repository](http://c2.com/ppr/index.html):  list of pattern language documents, and a wiki site for not-quite-yet patterns​​​
* [creatingminds](http://creatingminds.org/): "Tools for creativity and Innovation",  in terms of "When to use it" and "How to use it"

# ​Examples of pattern formats
Suggestions for writing patterns: [hillside​](), [pattern languages](http://c2.com/cgi/wiki?TipsForWritingPatternLanguages), [tips for editors​](http://c2.com/doc/TipsForEditors.html)

* [Portland form](http://c2.com/ppr/about/portland.html): narrative form, used in software patterns ([examples](http://c2.com/ppr/titles.html)) organised around statements of "such and so forces create this or that problem, therefore, build a thing-a-ma-jig to deal with them." ​

* http://g.oswego.edu/dl/pd-FAQ/pd-FAQ.html

>      IF   you find yourself in CONTEXT
>           for example EXAMPLES,
>           with PROBLEM,
>           entailing FORCES
>      THEN for some REASONS,
>           apply DESIGN FORM AND/OR RULE
>           to construct SOLUTION
>           leading to NEW CONTEXT and OTHER PATTERNS​


* "Design patterns" book: 
starting out with the design forms and/or rules and then describing problems, contexts, and examples to which they apply

