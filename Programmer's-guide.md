# Overview 
The Excess compiler follows the following principles:

* **declarative**: extensions writers will inform the compiler of the changes to be made, they will not perform any parsing, semantic binding or code generation.
* **extension agnostic**: There is no knowledge of extensions in the compiler. All extensions will be injected into the compiler at run time. As such, a compiler without extensions is little more than a host language compiler.
* **pipelined**: All phases of the compiling process will be available to developers: lexical, syntactical and semantical passes will be performed linearly. Developers will be able to intervene in all such passes.
* **match and transform**: In general, developers will be asked to describe a pattern for the engine to match in any pass. Conversely, developers will instruct the compiler how to transform said patterns when matched. These transformation will mainly be specified as free functions.
* **document based**: Source code will be treated as an evolving document unto which changes are made. Such changes can be scheduled at any point in the future and passes shall not yield until all its changes have been applied. Changes can be either global (applied to the whole document) or local (applied to single nodes)
* **scoped**: A hierarchical state will be kept throughout the compilation process and will be available to transform functions. This scope will provide access to compilation items (such as the current document) as well as custom data stored by extensions. 

## Pipeline Overview

The pipeline in Excess follows the traditional path of compilers, the source document is parsed into tokens, then a syntax tree is built and then semantic meaning is assigned to the nodes in the tree. In addition, the compiler offers access to an environment interface where the user can configure compilation level properties, such as dependencies.

The following sections will go in detail into all sections of the pipeline.

## Lexical 

In the lexical pass the compiler will tokenize the source text, then iterate over all tokens trying to find a match as injected. Once a match is found, the corresponding transformation is invoked and its results substituted in the token stream. Alternatively, if the transformation is a syntactical one the tokens will be marked and once the syntax tree is built the node corresponding to the lexical match will be transformed.

By convention, the lexical pass is accessed via the "lexical" variable. On the website this variable is automatically created and assigned. Outside of it, the lexical pass can be accessed through the compiler as in: compiler.Lexical()

### Matching

The lexical pass injects changes into the compilation process by creating matches. A lexical match is a collection 
of tokens that occur linearly in the source text. A match is created by calling the lexical.match() method, an extension can create as many matches as it deems necessary.

   