## RTF Parsing ##

The RTF parser transforms RTF-encoded text to plain text with UIMA CAS annotations supplementing with data about the document's RTF formatting. RTF parsing is implemented and in production.

## Label Patterns ##

Coming soon.

## Sentence ##

Delegates to OpenNLP MaxEnt Sentence detector. Allows for rules that conditionally split if OpenNLP misses sentence splits. The sentence component is currently being retrained on better, more representative data. 

## Tokenization ##

The tokenizer is a Penn-like tokenization that uses rule based methods to: break on whitespace, break on all punctuation except periods, and break on the last period of a sentence. This component is complete and used in production.

## NER ##

Coming soon.

## Spelling ##

## PoS Tagger ##

## Term Token Merger ##

## Acronyms ##

## Concept Detection ##

## Parsing ##

## Social History ##

## Negation ##

## Uncertainty and Temporality ##

