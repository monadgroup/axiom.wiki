The compiler currently has a single pass that emits to LLVM, however this makes things hard for many reasons. A two-pass architecture would be good for a few reasons:

 - Surface/extraction logic can be much neater with faster generated code and can make more sense to the user
   - Currently whether a node should be active is validated per-node based on its inputs.
   - It would be better to do this by finding all nodes in an "extracted group" and conditionally enabling/disabling all of them
   - or, even better, actually allocating/freeing memory when a voice is pressed
 - Controls can have attached data and UI data (which is only included in the editor)
 - The runtime and editor can have a better way to introspect control state
 - Exports can output to multiple platforms
 - Exports can output a much more optimized version of the graph, where group nodes are either flattened or de-duplicated, controls are directly connected to their group (rather than through a pointer)

The MIR should take into account the following things:

 - Control groups - the process of going from editor structure to MIR should involve resolving control groups
 - Composition/groups - these should be un-abstracted, and exposed controls treated as first-class citizens
 - Incremental compilation - going from both editor structure to MIR, and MIR to LLVMIR, should be possible to be done incrementally to avoid lagging on modification in large projects. If parent surfaces don't need to be recompiled when children are, that would be even better
 - Compile-and-commit - compilation should be able to be done on nodes in order to get syntactical feedback , such as invalid function calls, while typing - but this shouldn't be "committed" to the actual running code
