The IronMeta parser generator provides a programming language and application for generating pattern matchers on arbitrary streams of objects. It is an implementation of Alessandro Warth's [OMeta](http://tinlizzie.org/ometa/) system in C#.

IronMeta is available under the terms of the [[BSD License|License]].

# The IronMeta Language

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