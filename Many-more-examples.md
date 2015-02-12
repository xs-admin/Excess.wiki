In this page you can found a list of other extensions available in the source code. First, a recreation of **xs**, my old language. This extensions mostly cover the gamut of possibilities offered by the platform, including:

*  JS-style [function](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Functions.cs) as lambdas 
*  JS-style [function](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Functions.cs) as method, with return type inference 
*  JS-style [function](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Functions.cs) inside of code blocks 
*  [function](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Functions.cs) as types 
*  [method](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Members.cs) construct with return type inference and automatic visibility 
*  [property](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Members.cs) construct, with type inference, automatic visibility, initialization 
*  [constructor](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Members.cs) construct 
*  Delegate-less [event](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Events.cs) declaration 
*  Syntactic [event](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Events.cs) handlers: on click(args) {} 
*  JS-style [arrays](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Arrays.cs): var x = [1, 2, 3]; 
*  [typedef](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/XS/Typedef.cs) construct, supporting generic parameters, etc. 2 variations. 

You can also see usage tests for these [here](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler.Tests/XSUsage.cs). Additionally, we'll start publishing extensions as they happen, currently we support:

* [asynch](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/Extensions/Asynch.cs)
* [synch](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/Extensions/Asynch.cs)
* [match](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/Extensions/Match.cs)
* [contract](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler/Extensions/Contract.cs)

With tests for these extensions available [here](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler.Tests/ExtUsage.cs). Finally, general tests for the platform can be found [here](https://github.com/xs-admin/Excess/blob/master/Excess.Compiler.Tests/Usage.cs).

Enjoy