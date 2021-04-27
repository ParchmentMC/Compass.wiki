## Input File Format

In the following formats, tab characters (and not 4 spaces) are used for indentation.

Class and package names must be in binary form; using forward slashes (`/`) as separators instead of periods/dots (`.`). This is the same format as reference class descriptors in method descriptors (`Lcom/example/ExampleClass$1;`).

The <strong>`(mapping)`</strong> denotes the type of mapping used for the entry. The mapping type guaranteed to be present is `obf`, which dentoes the entry uses obfuscated names.

<sup>* optional, line may be absent</sup>

### Package

Format:
> ```
> # <mapping> package <package name>
> 	[javadoc]*
> 	[javadoc]*
> ```

Examples:
> ```
> obf package com/example/test1
> ```
> ```
> obf package com/example/test2
> 	The test2 package.
> 	
> 	There is a blank line between.
> 	The blank line also has the indentation.
> ```

### Class

Format:
> ```
> <mapping> class <class name>
> 	[javadoc]*
> 	[javadoc]*
> ```

Examples:
> ```
> obf class com/example/ExampleClass1
> ```
> ```
> obf class com/example/ExampleUtil$InnerClass
> 	An example utility class.
> 	
> 	Used to demonstrate various concepts.
> ```

### Method

Format:
> ```
> <mapping> method <class name> <method name> <signature>
> 	[javadoc]*
> 	[javadoc]*
> ```

Examples:
> ```
> obf method com/example/ExampleClass1 &lt;init> ([I)V
> ```
> ```
> obf method ExampleUtil$Inner main ([Ljava/lang/String;)V
> 	The main method for the utility class.
> 	
> 	Used to test the various utility methods from
> 	the console.
> ```
> <sup>In this case, the package for <code>ExampleUtil$Inner</code> is the default package.</sup>

### Parameter
The parameter index will always start from 0, even if the method is `static`. 

_(Note: reevaluate for when static method information is available)_

Format:
> ```
> <mapping> param <class name> <method name> <signature> <0-based index> <new name>
> 	[javadoc]*
> ```

Examples:
> ```
> obf param com/example/ExampleClass1 &lt;init> ([I)V 0 porque
> ```
> ```
> obf param ExampleUtil$Inner main ([Ljava/lang/String;)V 0 test
> ```
