## Overview
"Label Patterns" is an expression language, like regular expressions, for finding and matching specific patterns of labels on text. It exists as an analog for regular expressions that leverages upstream processing components during search; this allows for the results of complex machine learning, large data model, and previous rule-based components to be incorporated into new search and matching operations defined by a text expression.

## Example use cases
- Finding measurements using patterns that contain a labeled number and unit of measure.
- Finding specific phrase constructions for patterns of Part of Speech or parser labels.
- Identifying medication regimens by looking for a labeled medication and the dosage frequency.

## Advantages
- Reduces the amount of work that needs to be coded programmatically, convenience of a language designed for identifying these patterns in text. 
- By using previously identified labels, we can greatly reduce the complexity of patterns over using regular expressions, where a regular expression may have to use an alternation of several to dozens of terms, label patterns can use a single previously labeled type.
- Promotes separation of concerns and having debuggable intermediate labels.

## Technical details

For technical details of implementation and usage see [[Label Patterns|Label-patterns]].