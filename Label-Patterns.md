## Description
"Label Patterns" is an expression language for finding and matching specific constructions of labeled text. It exists as an analog for regular expressions that leverages upstream processing components during search; this allows for the results of complex machine learning, large data model, and previous rule-based components to be incorporated into new search and matching operations defined by a text expression.

## How it works

A label pattern is compiled from a string expression into a directed graph (or non-deterministic finite automata) of search operations. As it steps through the graph of search operations, the engine keeps track of two regions. First, there is a **search region**, which is the text that can be potentially consumed to match against the pattern. Second, there is **matched region** which defines the portion of text that has already been matched by the visited nodes of the operations graph. Each search operation in the expression has the potential to expand the matched region. It does standard regular-expression-like backtracking where if an attempted path fails, it will unwind to a previous node and attempt a new path until it finds a match.

In a search process it terminates either as a success when it fulfills the pattern, returning the matched region as a hit, or as a failure when the search region has been exhausted without fulfilling the entire pattern. The search process can be continued from the end of the current matched region with the remainder of the search region to find multiple instances of the same construction. After a search, the searcher object makes available any group names or named types for access.

In a match process the engine will attempt to find a match like in search, returning as a success if the entire search region is matched, or as a failure if there is not match or only part of the search region is matched.

## Constructs and elements 
### Atomic Unit
In regular expressions the atomic unit is either a character or a character group, e.g. [A-Zab]. In label patterns the atomic unit is a *Type Match* defined by the following
<pre>
<i>typeMatch</i>       := variableName:<i>typeDescription</i>
                := <i>typeDescription</i>
<i>typeDescription</i> := TypeNameOrAlias{<i>properties</i>}
                := TypeNameOrAlias
<i>properties</i>      := accessor=value,<i>properties</i>
                := accessor=value
                := accessor=$BackReference
</pre>

Example:

    term:DictionaryTerm{tui="T034"}

Definitions
- variableName: tells the engine to store the value of the label so it can be accessed after completion of the search
- TypeNameOrAlias: the java qualified type name of the labeled type, also accepts a map of aliases for shortened names
- accessor=value: a property qualifier, only matches if the result of calling the accessor method provides the defined value. Values can be strings, booleans, or numbers, either floating point or integer.
- accessor=$BackReference: references to a group name or variable named type match previously found by the engine. In this case the accessor method needs to return a span equal to the span of that matched group or variable-named type in order for the type match to succeed.

### High level constructs (in order of operation precedence)
- Alternation: _A | B_ 
  
  Will attempt to match expression _A_ and if that fails will attempt to match expression _B_
- Concatenation: _A B_ 
  
  Will attempt to match expression _A_ and then will attempt to match expression _B_, backtracking and trying different matches of _A_ or _B_ in case of failure.

### Groups
- Pinning group: _[t A]_ or _[t A & B]_ or _[t A & B & C]_ etc. 
  
  Matches the type match _t_ then *pins* the search region to the bounds of the label matched to _t_ for attempt to match the sub-expression _A_. Has the option of using a *union* defined by the _&_ symbol.
    - Seeking pinning group: _[?t A]_ 
      
      A regular pinning group will attempt to match the first instance of the specified type, and will fail if it does not. A seeking pinning group will iterate through the labels with the specified type until it reaches a match, or fail if it does not find any within the search region.
    - Covering pinning group: _[!t A]_ 

      In this case, the span of the pinning group must match the entire search region of the current context. For example, useful in nested pinning groups when looking for a label that has the same bounds as the label it is nested in.
- Regular group: _(\<name\> A)_ or _(A)_ 

  A group defines a local expression, useful for example doing alternations within a greater expression. Can be named, in which case the Span the group matches against is stored for retrieval after the engine finishes with a match.
    - Positive lookahead group: _(=A)_ 

      Like zero-width positive lookahead for regular expressions, matches an expression in the current search region, but does not consume any of the search region.
    - Negative lookahead group: _(!A)_ 

      Zero-width, makes sure that the search region does not contain a match for the expression.

### Repetitions
Repetitions can follow any group or Type Match.
- _a?_: greedy optional, 0 or 1 of element _a_, will try to match before continuing
- _a?+_: possessive optional, 0 or 1 of element _a_, if it matches A and fails further in the expression, it will not release a and backtrack it will simply fail
- _a??_: reluctant / lazy optional, 0 or 1 of element _a_, will first try to not match _a_ and continue the expression, only attempt to match the element if the remainder of the expression fails without it
- _a*_: greedy Kleene star, matches _a_ as much as possible, backtracking if the remainder of the expression fails
- _a*+_: possessive Kleene star, matches _a_ as much as possible, no backtracking
- _a*?_: reluctant Kleene star, matches _a_ as much as necessary to get the remainder of the expression to pass
- _a+_ greedy Any, matches _a_ at least 1 time and as much as possible, backtracking if necessary
- _a++_: possesive Any, matches _a_ at least 1 time and as much as possible, no backtracking
- _a+?_: reluctant Any, matches _a_ at least 1 time and as much as necessary to get the remainder of the expression to pass
- Curlies: curly repetitions have a range definition
    - _{min}_: match exactly _min_ times
    - _{min,}_: match at least _min_ times
    - _{min,max}_: match at least _min_ times and at most _max_ times
- _a{b,c}_: greedy curly, matches _a_ as many times between _b_ and _c_ before continuing, it will back off if the remainder of the expression fails
- _a{b,c}+_: possessive curly, matches _a_ as many times as possible, failing if that amount is not between b and c
- _a{b,c}?_: reluctant curly, matches _a_ at least b times and as many times up to c for the remainder of the expression to pass

## Examples
### Prepositional phrase
    
    [Sentence (?<phrase> [?ParseToken PartOfSpeech=IN] ParseToken??
                [ParseToken PartOfSpeech=NN|PartOfSpeech=NNS]+
              )
    ]

### Number ranges

    [from:ParseToken PartOfSpeech=CD] Token{text="to"} [to:Token PartOfSpeech=CD]

### Measurements (Simple)

    [number:ParseToken PartOfSpeech=CD] ParseToken{text="-"}? 
      (<?value>
	  ParseToken{text="mg"} | ParseToken{text="mL"} |
	  ParseToken{text="cc"}
      )

### One-token concepts

    [!DictionaryConcept ParseToken]