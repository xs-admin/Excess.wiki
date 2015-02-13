# Lexical Reference

In the lexical pass the compiler will tokenize the source text, then iterate over all tokens trying to find a match as injected. Once a match is found, the corresponding transformation is invoked and its results substituted in the token stream. Alternatively, if the transformation is a syntactical one the tokens will be marked and once the syntax tree is built the node corresponding to the lexical match will be transformed.

By convention, the lexical pass is accessed via the "lexical" variable. On the website this variable is automatically created and assigned. Outside of it, the lexical pass can be accessed through the compiler as in: compiler.Lexical()

## Matching

The lexical pass injects changes into the compilation process by creating matches. A lexical match is a collection 
of tokens that occur linearly in the source text. A match is created by calling the lexical.match() method, an extension can create as many matches as it deems necessary.

For example: 

    lexical
        .match()
            .any(new[] { '(', '=', ',' }, named: "start", matchDocumentStart: true)
            .enclosed('[', ']', start: "open", end: "close")

Will match any of the characters listed (open parenthesis, the equal operator or a comma) as well as the start of the code fragment being analyzed. Once a match is found the search will move to the next token and try to match an open bracket followed by an arbitrary number of tokens and a closed bracket. The following sequences are example of token streams that will result in a match:

    foo([1, 2, 3])
    foo(1, [2, 3, 5])
    var foo = [2, 3, 5]

But it will not match:

    var foo = new int[] {2, 3, 5}

The matched tokens (or token sequences) can be assigned identifiers to be used later in the transformation process. In this case, the first character in the match can be referenced as "start", the open bracket as "open" and so on.

It should be noted that matched token sequences will be themselves matched prior to transformation and that fact creates the need for **matchDocumentStart**. For instance: 

    foo([[1, 2, 3], 2, 3])

Will match the outer array first and then the inner one based on the premise that the inner array is at the beginning of the inner stream.

Lexical matching is represented in code by the ILexicalMatch interface and it provides the following matching methods:

* **token**: a particular token 
* **any**: any token from the provided list
* **optional**: any token from the provided list or any other token
* **enclosed**: the _open_ token, followed by an arbitrary list, followed by the _close_ token. Note that inner occurrences of the open and and close token will be matched as well.
* **many**: an arbitrary list of tokens
* **identifier**: a single identifier (as opposed to non-alphanumeric tokens)
* **until**: an arbitrary list of tokens ending in one particular token

The methods offer multiple variations, including free functions. 

## Transforming

A fluid sequence of matching methods is interrupted by a call to the **then** method of the ILexicalMatch interface. This will signal the transformation to be applied to a successful match. For instance:

    lexical
        .match()
            .any(new[] { '(', '=', ',' }, named: "start", matchDocumentStart: true)
            .enclosed('[', ']', start: "open", end: "close")
            .then(lexical.transform()
                .insert("new []", after: "start")
                .replace("open", "{")
                .replace("close", "}"));

Will apply the following transformation to a successful match: the tokens "new []" will be added after the token named "start" and the brackets will be substituted by curly braces, effectively outputting the correct C# syntax for arrays (which is a little verbose for my taste).

The descriptive transformation signaled by _lexical.transform()_ is offered as a simple way of performing custom transformation, but it is not the only way. Three other ways are offered via **then**:

### Lexical Transformation
    
A free function with the signature: _TokenSequence function(TokenSequence input, Scope scope)_, which receives the matched token sequence and produces a transformed sequence. Alternatively a free function with the signature _TokenSequence function(TokenSequence input, ILexicalMatchResult match, Scope scope)_ is accepted, where match provides additional access to the match result, including assigned identifiers.
 
### Syntactical and Semantical Transformation

Sometimes a lexical result is fine as it comes, but the extension writer would like to transform the syntactical nodes associated with the match (or the same nodes, once semantic information is available). For such purposes the lexical match interface offers versions taking free functions with the following signatures:

* **syntactical**: Node function(Node input, Scope scope)
* **semantical**: Node function(Node input, SemanticMode model, Scope scope)

### A combination of both techniques

Sometimes the extension writer wants to both transform the token stream AND apply further transformations in subsequent passes. This is achieved by using a lexical.transform() object and calling the **then** method to it after the declared transformations. It should be noted that this is a different **then** function as the one discussed previously, for instance:

    lexical
        .match()
            .any(new[] { '(', '=', ',' }, named: "start", matchDocumentStart: true)
            .enclosed('[', ']', start: "open", end: "close")
            .then(lexical.transform()
                .insert("new []", after: "start")
                .replace("open", "{")
                .replace("close", "}")
                .then(VerifyArrayType));

Where **VerifyArrayType** would be a semantical function aimed at making sure the type of the items of the array matches.

## Extensions

In addition to the **match** functionality, the lexical interface offers a high level **extension** method that matches the common variations of extensions, the API is:

    lexical
        .extension("ext_name", kind, transform);

Where transform is either a syntactical or semantical free function as described above, optionally receiving an LexicalExtension object containing the extension items (name, parameters, body).