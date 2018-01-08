## Overview
"TagEx", short for tag expressions, is an expression language, like regular expressions, for finding and matching patterns of tagged text. It exists as an analog for regular expressions that leverages upstream processing components during search; this allows for the results of complex machine learning, large data model, and previous rule-based components to be incorporated into new search and matching operations defined by a text expression.

## Example use cases
- Find measurements using patterns that contain a tagged number and unit of measure.
- Find specific phrase constructions for patterns of Part of Speech or parser tags.
- Identify medication regimens by looking for a tagged medication and the dosage frequency.

## Advantages
- Reduces the amount of work that needs to be coded programmatically, and adds the convenience of a language designed for identifying these patterns in text. 
- By using previously identified tags, we can greatly reduce the complexity of patterns versus using regular expressions. A regular expression may have to use an alternation of several to dozens of terms, TagEx can use a single previously tagged type.
- Promotes separation of concerns and having debuggable intermediate tags.

## Technical details

For technical details of implementation and usage see [[TagEx|TagEx]].