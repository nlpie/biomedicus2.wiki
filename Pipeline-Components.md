# Pipeline Components
- [Readers](#readers)
- [RTF Pipeline](#rtf-pipeline)
- [Default Clinical Documents Pipeline](#default-pipeline)
- [Social History Pipeline](#social-history)
- [Writers](#writers)

## Readers / [[Artifact|Data-Structures-and-Type-System]] Sources

### Text Files Artifact Source

Creates a collection for processing by reading files in a directory, storing their plain text file contents into a specific Document name on each artifact.

<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Implementation location</dt>
  <dd>biomedicus-core/src/main/java/edu/umn/biomedicus/io/TextFilesArtifactSource.java</dt>
  <dt>Descriptor</dt>
  <dd>desc/cr/TextFilesArtifactSource.xml</dd>
</dl>

### JDBC Artifact Source

Creates a collection for processing by running a query against a database table using JDBC, using one column as the text of a Document, and allowing for other columns to be stored as Metadata.

<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Implementation location</dt>
  <dd>biomedicus-core/src/main/java/edu/umn/biomedicus/io/JdbcArtifactSource.java</dt>
  <dt>Descriptor</dt>
  <dd>desc/cr/JdbcArtifactSource.xml</dd>
</dl>

## RTF Pipeline

### Rich Text Format (.rtf) Reader
The RTF reader reads and parses RTF-encoded text to plain text with UIMA CAS annotations supplementing with data about the document's RTF formatting.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-rtf/src/main/java/edu/umn/biomedicus/rtf and biomedicus-uima/src/main/java/edu/umn/biomedicus/uima/rtf</dt>
  <dt>Descriptor</dt>
  <dd>desc/cr/RtfCollectionReader.xml <br/>desc/ae/RtfDocumentAggregatePipeline.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.type.RowAnnotation<br/>edu.umn.biomedicus.type.CellAnnotation<br/> edu.umn.biomedicus.type.NestedRowAnnotation<br/>edu.umn.biomedicus.type.NestedCellAnnotation<br/> edu.umn.biomedicus.type.ParagraphAnnotation<br/>edu.umn.biomedicus.rtfuima.type.Bold<br/> edu.umn.biomedicus.rtfuima.type.Italic<br/> edu.umn.biomedicus.rtfuima.type.Underline</dd>
</dl>

## Default pipeline

The default pipeline, in the descriptor file desc/ae/DefaultClinicalDocumentsPipeline.xml, consists of the following:
- [Sentence Detector](#sentence-detector)
- [Section Detector](#section-detector)
- [Penn-like Tokenizer](#penn-like-tokenizer)
- [Number Recognizer](#number-recognizer)
- [Part of Speech Tagger](#part-of-speech-tagger)
- [Normalizer](#normalizer)
- [Term Token Merger](#term-token-merger)
- [Acronym Detector](#acronym-detector)
- [Concept Detector](#concept-detector)
- [Modification Detector](#modification-detector-negation-uncertainty-and-temporality)

### Sentence Detector
Delegates to OpenNLP MaxEnt Sentence detector. Allows for rules that conditionally split if OpenNLP misses sentence splits. The sentence component is currently being retrained on better, more representative data. 
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed, needs improvement</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/sentence</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/SentenceDetector.xml</dd>
  <dt>CAS annotations produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.Sentence</dd>
</dl>

### Section Detector
Detects sections using a simple regular expression rule-based model.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/sections</dt>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/semantics/RuleBasedSectionDetector.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.Section<br/>edu.umn.biomedicus.uima.type1_6.SectionTitle<br/>edu.umn.biomedicus.uima.type1_6.SectionContent</dd>
</dl>

### Penn-like Tokenizer
Tokenizes according to rules used in the Penn Treebank: break on whitespace, break on all punctuation except periods, and break on the last period of a sentence. Requires sentences to be tagged to work properly.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>PennLikePhraseTokenizer.java and PennLikeTokenizer.java in biomedicus-core/src/main/java/edu/umn/biomedicus/tokenization/</dt>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/PennLikeTokenizer.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.ParseToken</dd>
</dl>

### Number Recognizer
The number recognizer normalizes both decimal numerals and English numerals into a structured decimal value.
<dl>
  <dt>Status</dt>
  <dd>Testing, next release</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>biomedicus-core/src/main/java/edu/umn/biomedicus/measures/NumberRecognizer.java</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/lexical/NumberRecognizer.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_8.Number</dd>
</dl>

### Spell Checker
The spelling component consists of three modules: misspelling detection, language modeling, and spell correction.
<dl>
  <dt>Status</dt>
  <dd>Development</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/spelling</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/lexical/MisspellingDetector.xml
desc/ae/annotator/lexical/MisspellingCorrector.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.Misspelling<br/>edu.umn.biomedicus.uima.type1_6.SpellCorrection</dd>
</dl>

### Part of Speech Tagger
The part of speech (PoS) tagger identifies parts of speech using a Hidden Markov Model approach augmented by an unknown words model. It is based on the [TnT Part of Speech Tagger](http://www.coli.uni-saarland.de/~thorsten/tnt/).
<dl>
  <dt>Status</dt>
  <dd>Implemented, tested and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/tnt</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/PosTagger.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.PartOfSpeechTag</dd>
</dl>

### Normalizer
The normalizer uses a dictionary lookup mechanism to find SPECIALIST Lexicon normalized forms for word and part of speech pairs in the document, if it can't find the specialist normal form it will use the word itself reduced to all lowercase.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/normalization</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/lexical/Normalizer.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_7.NormForm</dd>
</dl>

### Term Token Merger
Creates "term tokens" by merging tokens separated only be the characters - / \\ ' _
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>TermTokenMerger.java and TermTokenMergerProcessor.java in biomedicus-core/src/main/java/edu/umn/biomedicus/tokenization</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/TermTokenMerger.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.TermToken</dd>
</dl>

### Acronym Detector
The acronym model detects acronyms and abbreviations using string match to acronyms and orthographic characteristics for unknown acronyms. Context-based disambiguation for acronyms with multiple possible expansions ("senses"). The acronym module is finished and running as part of the default pipeline, and has been evaluated for publication.
<dl>
  <dt>Status</dt>
  <dd>Implemented, tested and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/acronym</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/semantics/AcronymProcessor.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.Acronym</dd>
</dl>

### Concept Detector
Concept detection uses dictionary lookup matching phrases, token bag-of-words, and normalized token bag-of-words from sliding windows of text to concepts in the UMLS Metathesaurus.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/concepts</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/semantics/DictionaryConceptRecognizer.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.DictionaryTerm<br/>edu.umn.biomedicus.uima.type1_6.DictionaryConcept</dd>
</dl>

### Modification Detector: Negation, Uncertainty, and Temporality

Implemented using a "cue words" method where the context around a concept is searched for words that indicate negated, historical/past, or uncertain/probable status.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>Yes</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/modification</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/semantics/Modification.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.ModificationCue <br/>edu.umn.biomedicus.uima.type1_6.Negated <br/>edu.umn.biomedicus.uima.type1_6.Historical <br/>edu.umn.biomedicus.uima.type1_6.Probable</dd>
</dl>

### Constituency Parser

*Stanford Shift-Reduce Parser*

Uses the Stanford Shift-Reduce parser: https://nlp.stanford.edu/software/srparser.shtml to attach constituency parses to sentences. This is only available as part of the [BioMedICUS GPL Additions](https://github.com/nlpie/biomedicus-gpl).
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-gpl/src/main/java/edu/umn/biomedicus/gpl/stanford/parser</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/StanfordConstituencyParser.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.ConstituencyParse</dd>
</dl>

### Dependency Parser

*Stanford*

Uses the Stanford Neural Network transition dependency parser: https://nlp.stanford.edu/software/nndep.shtml to attach depenency parses to sentences. This is only available as part of the [BioMedICUS GPL Additions](https://github.com/nlpie/biomedicus-gpl).
<dl>
  <dt>Status</dt>
  <dd>Design phase</dd>
</dl>

*Google Syntaxnet*

Uses the Google Syntaxnet [Parsey McParseface](https://github.com/tensorflow/models/tree/master/syntaxnet) model to parse dependency trees and attach to their sentences. Requires a separate installation of Syntaxnet and configuration.
<dl>
  <dt>Status</dt>
  <dd>Implemented and deployed</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/syntaxnet</dd>
  <dt>Descriptor</dt>
  <dd>desc/ae/annotator/syntax/SyntaxnetParser.xml</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.DependencyParse</dd>
</dl>


## Social History
The social history component uses a three stage pipeline to extract social history information: identify, parse, and use parse data to detect whether candidates are social history-related. This is implemented, but has not yet been evaluated.
<dl>
  <dt>Status</dt>
  <dd>Implemented</dd>
  <dt>Enabled by default?</dt>
  <dd>No</dd>
  <dt>Implementation location</dt>
  <dd>Classes in biomedicus-core/src/main/java/edu/umn/biomedicus/socialhistory</dd>
  <dt>CAS Annotations Produced</dt>
  <dd>edu.umn.biomedicus.uima.type1_6.SocialHistoryCandidate<br/>edu.umn.biomedicus.uima.type1_6.SubstanceUsageElement</dd>
</dl>

## Writers

# Component Status Summary

| Component                                                                            | Status      | Default pipeline
| ------------------------------------------------------------------------------------ | ----------- | ------------------
| [Rich Text Format (.rtf) Reader](#rich-text-format-rtf-reader)                       | production  | N/A
| [Sentence Detector](#sentence-detector)                                              | production  | yes
| [Section Detector](#section-detector)                                                | development | yes
| [Penn-like Tokenizer](#penn-like-tokenizer)                                          | production  | yes
| [Number Recognizer](#number-recognizer)                                              | development | yes
| [Spell Checker](#spell-checker)                                                      | design      | N/A
| [Part of Speech Tagger](#part-of-speech-tagger)                                      | production  | yes
| [Normalizer](#normalizer)                                                            | production  | yes
| [Term Token Merger](#term-token-merger)                                              | production  | yes
| [Acronym Detector](#acronym-detector)                                                | production  | yes
| [Concept Detector](#concept-detector)                                                | production  | yes
| [Modification Detector](#modification-detector-negation-uncertainty-and-temporality) | production  | yes
| [Constituency Parsing - Stanford](#stanford-shift-reduce-parser)                     | production  | no (requires GPL)
| [Dependency Parsing - Stanford](#stanford)                                           | production  | no (requires GPL)
| [Dependency Parsing - Google](#google-syntaxnet)                                     | production  | no
| [Social History](#social-history)                                                    | testing     | no (requires parser)