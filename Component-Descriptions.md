## Rich Text Format (.rtf) Reader ##

The RTF reader reads and parses RTF-encoded text to plain text with UIMA CAS annotations supplementing with data about the document's RTF formatting.
<dl>
  <dt>Status</dt>
  <dd>Implemented and released</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Descriptor</dt>
  <dd>desc/cr/RtfCollectionReader.xml <br/>desc/ae/RtfDocumentAggregatePipeline.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.type.RowAnnotation<br/>edu.umn.biomedicus.type.CellAnnotation<br/> edu.umn.biomedicus.type.NestedRowAnnotation<br/>edu.umn.biomedicus.type.NestedCellAnnotation<br/> edu.umn.biomedicus.type.ParagraphAnnotation<br/>edu.umn.biomedicus.rtfuima.type.Bold<br/> edu.umn.biomedicus.rtfuima.type.Italic<br/> edu.umn.biomedicus.rtfuima.type.Underline</dd>
</dl>


## Sentence Detector ##

Delegates to OpenNLP MaxEnt Sentence detector. Allows for rules that conditionally split if OpenNLP misses sentence splits. The sentence component is currently being retrained on better, more representative data. 
<dl>
  <dt>Status</dt>
  <dd>Implemented and released, needs improvement</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/SentenceDetector.xml</dd>
  <dt>CAS annotations produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.Sentence</dd>
</dl>

## Penn-like Tokenizer ##
Tokenizes according to rules used in the Penn Treebank: break on whitespace, break on all punctuation except periods, and break on the last period of a sentence. Requires sentences to be tagged to work properly.
<dl>
  <dt>Status</dt>
  <dd>Implemented and released</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/PennLikeTokenizer.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.ParseToken</dd>
</dl>

## Number Detector ##
The number detector normalizes both decimal numerals and English numerals into a structured decimal value.
<dl>
  <dt>Status</dt>
  <dd>Testing, next release</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/lexical/NumberRecognizer.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_8.Number</dd>
</dl>

## Spell Checker ##

The spelling component consists of three modules: misspelling detection, language modeling, and spell correction.
<dl>
  <dt>Status</dt>
  <dd>Development</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/lexical/MisspellingDetector.xml
desc/ae/annotator/lexical/MisspellingCorrector.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.Misspelling
edu.umn.biomedicus.uima.type1_6.SpellCorrection</dd>
</dl>

## Part of Speech Tagger ##

The part of speech (PoS) tagger identifies probabilities of the current word using the PoS from the previous two words and the following word. Part of speech is developed and released, with evaluation for publication.

## Term Token Merger ##

The term token merger has dependencies on token and part of speech, and is implemented as two separate processors: the term token merger and the normalizer. The term token merger is implemented as a rule based processor, while the normalizer uses token and part of speech to look up the normalized dictionary form. This is in development.

## Acronym Detector ##

The acronym model detects acronyms and abbreviations using string match to acronyms and orthographic characteristics for unknown acronyms. Context-based disambiguation for acronyms with multiple possible expansions ("senses"). The acronym module is finished and running as part of the default pipeline, and has been evaluated for publication.

## Concept Detector ##

Concept detection uses dictionary lookup using phrases, token vectors, and normalized token vectors. This is currently finished and running.

## Constituency Parser ##

Parsing is provided by a number of third party options, offering two kinds of parsing: Dependency parsing (provided by Google, via the SyntaxNet dependency parser, and Stanford, via their Shift-Reduce dependency parser. This is implemented but not part of the default pipeline.

## Dependency Parser ##



## Social History ##

The social history component uses a three stage pipeline to extract social history information: identify, parse, and use parse data to detect whether candidates are social history-related. This is implemented, but has not yet been evaluated.

## Negation ##

Coming soon.

## Uncertainty ##

Coming soon.

