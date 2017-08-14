## RTF Parsing ##

The RTF parser transforms RTF-encoded text to plain text with UIMA CAS annotations supplementing with data about the document's RTF formatting.
|||
|-|-|
| Status | Implemented and released |
| Descriptor | desc/cr/RtfCollectionReader.xml desc/ae/RtfDocumentAggregatePipeline.xml |
| Annotations Produced | edu.umn.biomedicus.type.RowAnnotation edu.umn.biomedicus.type.CellAnnotation edu.umn.biomedicus.type.NestedRowAnnotation edu.umn.biomedicus.type.NestedCellAnnotation edu.umn.biomedicus.type.ParagraphAnnotation edu.umn.biomedicus.rtfuima.type.Bold edu.umn.biomedicus.rtfuima.type.Italic edu.umn.biomedicus.rtfuima.type.Underline |

## Sentence ##

Delegates to OpenNLP MaxEnt Sentence detector. Allows for rules that conditionally split if OpenNLP misses sentence splits. The sentence component is currently being retrained on better, more representative data. 

## Tokenization ##

The tokenizer is a Penn-like tokenization that uses rule based methods to: break on whitespace, break on all punctuation except periods, and break on the last period of a sentence. This component is complete and used in production.

## Spelling ##

The spelling component consists of three modules: misspelling detection, language modeling, and spell correction. The spelling component is in development.

## PoS Tagger ##

The part of speech (PoS) tagger identifies probabilities of the current word using the PoS from the previous two words and the following word. Part of speech is developed and released, with evaluation for publication.

## Term Token Merger ##

The term token merger has dependencies on token and part of speech, and is implemented as two separate processors: the term token merger and the normalizer. The term token merger is implemented as a rule based processor, while the normalizer uses token and part of speech to look up the normalized dictionary form. This is in development.

## Acronyms ##

The acronym model detects acronyms and abbreviations using string match to acronyms and orthographic characteristics for unknown acronyms. Context-based disambiguation for acronyms with multiple possible expansions ("senses"). The acronym module is finished and running as part of the default pipeline, and has been evaluated for publication.

## Concept Detection ##

Concept detection uses dictionary lookup using phrases, token vectors, and normalized token vectors. This is currently finished and running.

## Parsing ##

Parsing is provided by a number of third party options, offering two kinds of parsing: Dependency parsing (provided by Google, via the SyntaxNet dependency parser, and Stanford, via their Shift-Reduce dependency parser. This is implemented but not part of the default pipeline.

## Social History ##

The social history component uses a three stage pipeline to extract social history information: identify, parse, and use parse data to detect whether candidates are social history-related. This is implemented, but has not yet been evaluated.

## Negation ##

Coming soon.

## Uncertainty ##

Coming soon.

