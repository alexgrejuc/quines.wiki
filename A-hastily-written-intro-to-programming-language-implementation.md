Hi Kendrea,

This ended up getting super long. Oops! BogL is written in Haskell.

A programming language implementation can be broken up like this:


## lexical analysis


breaks up tokens for use in the parser

Ex: `1 + 1` is broken up into the tokens `[1, +, 2]`


## parsing 

uses tokens to construct an abstract syntax tree (AST)

Ex: 1 + 2 is parsed as

```
  +
 / \
1   2
```

In Haskell, I might represent this tree as `Add 1 2`


## type checking

Ex: there are rules that say
	1) An integer literal has type Int
	2) if the left and right operands of + have type Int, then + has type Int

Using these rules 1 + 2 has type Int.

In Haskell, I'd write this as

```
typecheck (IntLiteral i) = TypeInt
typecheck (Add l r)      = case (typecheck l, typecheck r) of
		              (TypeInt, TypeInt) -> TypeInt
                              _                  -> TypeError
```


## evaluation or code generation

The AST is traversed and recursively evaluated (in an interpreter) or machine instructions are generated for it (in a compiler). For an interpreter written in Haskell, I might write this as:

```
evaluate (IntLiteral i) = i
evaluate (Add l r)      = (evaluate l) + (evaluate r)
```

That is, the left and right sides of the `Add` node are recursively evaluated and then added using Haskell's addition operator. I won't get into how it works for a compiler, but I'll note that syntax-directed translation (e.g. directly mapping each part of the AST to machine code) is not really how most compilers work today.

After the design phase is over and and the feature is ready to be added to the language, a very vague description of my workflow is:

1) Write tests for the parser, type checker, and evaluator. 
2) Add new case(s) to the language grammar for that feature.
3) Modify the lexer to accept new tokens
4) Modify the parser to parse new trees
3) Handle these cases in the type checker.
4) Handle these cases in the evaluator.
