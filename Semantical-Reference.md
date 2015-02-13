# Semantical Reference

At the semantical pass, all the syntax should have been correctly transform into the underlying language and very few changes are expected. What is known at this point, however, is the complete list list of errors in the project. This is the reason no match and transform is offered in this pass (this might change in the future, shall the need arises). Instead, the extension writer is allowed a chance to correct errors produced by his/her extensions.

It should be noted, however, that transformations are completely legal in this pass, and only document-wide transformations are hidden.

## Error handling

The design of this pass has been greatly influenced by the underlying engine, and hence it may change in the future. At the moment, errors are identified by its name and any extension can register hooks into any possible error. The API is:

    semantics
        .error("CS0246", FixMissingType);

Where **FixMissingType** is an error handler (as opposed to a transform) function. The difference lies in the return type, where normal transform functions return the modified node and error handlers do not return anything. So, in order to make changes to the document, error handlers must schedule them to be performed later. The signature for an error handler is: _void function(Node input, Scope scope)_

## Transforming

Scheduled semantical transformations have a different signature for both differentiation and functionality, the aforementioned signature is _Node function(Node oldNode, Node newNode, Model model, Scope scope)_

The passing of two nodes has been forced by Roslyn's operation. The reason is that the SemanticModel is associated with a particular node and there are no guarantees that by the time we are processing that node it hasn't changed already. We try to make changes to the syntax tree in bulk as much as possible, with the side effect being that a node might have already changed due to one of its children being changed.

If you have no need for semantic info in your transform you are free to use the syntactical signature in your transforms.