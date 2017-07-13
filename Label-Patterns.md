## Description
"Label Patterns" is an expression language for finding and matching specific constructions of labeled text. It exists as an analog for regular expressions that leverages upstream processing components during search; this allows for the results of complex machine learning, large data model, and previous rule-based components to be incorporated into new search and matching operations defined by a text expression.

## How it works

A label pattern is compiled from a string expression into a directed graph (or non-deterministic finite automata) of search operations. As it steps through the graph of search operations, the engine keeps track of two regions. First, there is a **search region**, which is the text that can be potentially consumed to match against the pattern. Second, there is **matched region** which defines the portion of text that has already been matched by the visited nodes of the operations graph. Each search operation in the expression has the potential to expand the matched region. It does standard regular-expression-like backtracking where if an attempted path fails, it will unwind to a previous node and attempt a new path until it finds a match.

In a search process it terminates either as a success when it fulfills the pattern, returning the matched region as a hit, or as a failure when the search region has been exhausted without fulfilling the entire pattern. The search process can be continued from the end of the current matched region with the remainder of the search region to find multiple instances of the same construction.

In a match process the engine will attempt to find a match like in search, returning as a success if the entire search region is matched, or as a failure if there is not match or only part of the search region is matched.

## Constructs and elements 
### Atomic Unit
In regular expressions the atomic unit is either a character or a character group. 

### High level constructs (in order of operation precedence)
- Alternation: _ A | B _ will attempt to match expression _A_ and if that fails will attempt to match expression _B_
- Concatenation: _ A B _ will attempt to match expression _A_ and then will attempt to match expression _B_, backtracking and trying different matches of _A_ or _B_ in case of failure.
- Pinning group: _ [t A] _ or _ [t A & B] _ or _ [t A & B & C] _ etc. Matches the type match _t_ then defines the search region as the bounds of the 