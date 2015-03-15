The IronMeta parser generator provides a programming language and application for generating pattern matchers on arbitrary streams of objects. It is an implementation of Alessandro Warth's [OMeta](http://tinlizzie.org/ometa/) system in C#.

IronMeta is available under the terms of the [[BSD License|License]].

## The IronMeta Language

This section is an informal introduction to the features of the IronMeta language.

It uses the following IronMeta file named `Calc.ironmeta`, which is included in the IronMeta distribution. It can also be found in the `Samples/Calc` directory in the source.

The Calc grammar is much more complex than it needs to be in order to demonstrate some of the advanced functionality of IronMeta.

    // IronMeta Calculator Example
    
    using System;
    using System.Linq;
    
    ironmeta Calc<char, int> : IronMeta.Matcher.CharMatcher<int>
    {
        Expression = Additive;
    
        Additive = Add | Sub | Multiplicative;
    
        Add = BinaryOp(Additive, '+', Multiplicative) -> { return _IM_Result.Results.Aggregate((total, n) => total + n); };
        Sub = BinaryOp(Additive, '-', Multiplicative) -> { return _IM_Result.Results.Aggregate((total, n) => total - n); };
    
        Multiplicative = Multiply | Divide;
        Multiplicative = Number(DecimalDigit);
    
        Multiply = BinaryOp(Multiplicative, "*", Number, DecimalDigit) -> { return _IM_Result.Results.Aggregate((p, n) => p * n); };
        Divide = BinaryOp(Multiplicative, "/", Number, DecimalDigit) -> { return _IM_Result.Results.Aggregate((q, n) => q / n); };
    
        BinaryOp :first :op :second .?:type = first:a KW(op) second(type):b -> { return new List<int> { a, b }; };
    
        Number :type = Digits(type):n WS* -> { return n; };
    
        Digits :type = Digits(type):a type:b -> { return a*10 + b; };
        Digits :type = type;
    
        DecimalDigit = .:c ?( (char)c >= '0' && (char)c <= '9' ) -> { return (char)c - '0'; };
        KW :str = str WS*;
        WS = ' ' | '\n' | '\r' | '\t';
    }

We will go through this example line by line to introduce the IronMeta language:

## Comments

    // IronMeta Calculator Example

You may include comments anywhere in the IronMeta file. They may also be in the C-style form:

    /* C-Style Comment */

## Preamble

    using System;
    using System.Linq;

You can include C# `using `statements at the beginning of an IronMeta file. IronMeta will automatically add using statements to its output to include the namespaces it needs.

## Parser Declaration

    ironmeta Calc<char, int> : IronMeta.Matcher.CharMatcher<int>

An IronMeta parser always starts with the keyword `ironmeta`. Then comes the name of the parser (`Calc`, in this case), and the input and output types. The generated parser will take as input an `IEnumerable` of the input type, and return as output an object of the output type.

In this case, the Calc parser will operate on a stream of `char` values, and output an `int` value.

> Note: you must always include the input and output types.

You may also optionally include a base class:

    : IronMeta.Matcher.CharMatcher<int>

If you do not include a base class, your parser will inherit directly from `IronMeta.Matcher.Matcher`. The `IronMeta.Matcher.CharMatcher` class provides some specialized functionality for dealing with streams of characters.

## Rules

    Expression = Additive;

An IronMeta rule consists of a name, an pattern for matching parameters, a `=`, a pattern for matching against the main input, and a terminating semicolon `;` (for folks used to C#) or comma `,` (for folks used to OMeta):

In this case, the rule `Expression` has no parameters, and matches by calling another rule, `Additive`.

## Matching Input

You can use the period `.` to match any item of input, or you can use arbitrary C# expressions. The C# expressions may be a string literal, a character literal, an object created using the `new` keyword, or any other expression that is surrounded by curly braces:

    MyPattern = 'a' "b" {3.14159} {new MyClass()};

IronMeta will use the standard C# `object.Equals()` method to match the items.

You can also use anonymous object syntax (you don't need to surround the whole new expression with braces in this case):

    MyPattern = new { Name="MyName", Value="MyValue" }  new { Name="MyName", Value="MySecondValue" };

Literals that you define with anonymous types will be matched according to their public properties; if an input object has the same properties with the same values, it will be considered equal to the anonymous object.

The pattern literal can also be an `IEnumerable` of the input type, including C# strings for sequences of characters.

This eliminates the need for the OMeta `token` function; just use a string literal, or if you are matching on something other than characters, use a list:

    MyPattern = {new List<MyInputType>{ a, b, c }};

## Sequence and Disjunction

    Additive = Add | Sub | Multiplicative;

As is probably obvious from the other rules, you write a sequence of patterns by simply writing them one after the other, separated by whitespace.

To specify a choice between alternatives, separate them with `|`.

> Note: unlike in other parser generator formalisms, separating expressions with a carriage return does NOT mean they are alternatives! You must always use the `|`.

## Other Operators

You can modify the meaning of patterns with the following operators that appear after an expression:

- `?` will match zero or one time.
- `*` will match zero or more times.
- `+` will match one or more times.
- `{N}` will match N times.
- `{Min,Max}` will match at least Min times, and at most Max times.

These operators are all greedy –- they will match as many times a possible and then return that result.

You can stop them from matching by using the prefix operators:

- `&` as a prefix will match an expression but NOT advance the match position. This allows for unlimited lookahead.
- `~` as a prefix will match if the expression does NOT match. It will not advance the match position.

