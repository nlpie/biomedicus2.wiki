Pipelines
- [Default Clinical Documents Pipeline](#default-clinical-documents-pipeline)
- [Measures Pipeline](#measures-pipeline)
- [Time Pipeline](#time-pipeline)
- [RTF Pipeline](#rtf-pipeline)
- [Social History Pipeline](#social-history-pipeline)

# Default Clinical Documents Pipeline

The default pipeline for BioMedICUS clinical document analysis.

Descriptor location: ae/DefaultClinicalDocumentsPipeline.xml

Components
- [Token Candidates](#token-candidates)
- [Sentences](#sentences)
- [Sections](#sections)
- [Parse Tokens](#parse-tokens)
- [Measures Pipeline](#measures-pipeline)
- [Words](#words)
- [Parts of speech](#parts-of-speech)
- [Normalizer](#normalizer)
- [Term Tokens](#term-tokens)
- [Time Pipeline](#time-pipeline)
- [Acronyms](#acronyms)
- [Concepts](#concepts)
- [Modification](#modification)


## Token Candidates

New in 2.0.

Splits tokens according the Penn-treebank rules, doesn't split sentence-terminating periods since this is run before Sentences are available.

Descriptor location: ae/annotator/DetectTokenCandidates.xml

Output Labels:

- **biomedicus.v2.TokenCandidate**


## Sentences

Splits the document into sentences.

Descriptor location: ae/annotator/ONLPDetectSentences.xml

Output Labels:

- **biomedicus.v2.Sentence**
  - sentenceClass: Int - a classification. 0 being unknown, 1 being a confirmed sentence.


## Sections

Detects the section headers in the document using a simple rule-based system.

Descriptor locations: 
- ae/annotator/RuleBasedSectionHeaderDetector.xml
- ae/annotator/SectionContentLabeler.xml

Output Labels:

- **biomedicus.v2.Section** - the entire section include header and associated content
- **biomedicus.v2.SectionHeader**
- **biomedicus.v2.SectionContent**


## Parse Tokens

Uses sentences to split trailing periods off the last candidate tokens of sentences.

Descriptor location: ae/annotator/DetectParseTokens.xml

Output Labels:

- **biomedicus.v2.ParseToken**
  - text: String - the text of the token
  - hasSpaceAfter: Boolean - whether the token is followed by a space

## Words

Labels a unique vocabulary identifier for any known words.

Descriptor location: ae/annotator/LabelWordIndexes.xml

Output labels:

- **biomedicus.v2.WordIndex**
  - stringIdentifierIndex: Int - the unique identifier for the word

## Parts of Speech

Uses a TnT HMM model to labels the Penn Treebank part of speech for a word.

Descriptor location: ae/annotator/TnTPosTagger.xml

Output labels:

- **biomedicus.v2.PosTag**
  - partOfSpeech: PartOfSpeech/String - the part of speech tag

## Normalizer

Uses a dictionary lookup to label the canonical forms of words that are found in the SPECIALIST Lexicon.

Descriptor location: ae/annotator/Normalizer.xml

Output labels:

- **biomedicus.v2.NormForm**
  - normalForm: String - the string normal form of the word
  - identifier: Int - a unique vocabulary identifier for the norm form

## Term Tokens

Uses a ruleset to merge contractions and hyphenated parse tokens into term tokens. Examples "wo" and "n't" to "won't" and "sixty", "-", "year", "-", and "old" to "sixty-year-old".

Descriptor location: ae/annotator/MergeTermTokens.xml

- **biomedicus.v2.TermToken**
  - text: String - the text of the token
  - hasSpaceAfter: Boolean - whether the token is followed by a space

## Acronyms

Uses a statistical word vector space method to detect and disambiguate acronyms and abbreviations in text.

Descriptor location: ae/annotator/DetectAcronyms.xml

- **biomedicus.v2.Acronym** - the best disambiguation result according to score
  - text: String - the disambiguated text of the acronym/abbreviation.
  - hasSpaceAfter: Boolean - whether the acronym has a space following it before the next token.
  - score: Double - a dot product similarity based score for the acronym sense
- **biomedicus.v2.OtherAcronymSense** - other disambiguation results
  - text: String - the disambiguated text of the acronym/abbreviation.
  - hasSpaceAfter: Boolean - whether the acronym has a space following it before the next token.
  - score: Double - a dot product similarity based score for the acronym sense

## Concepts

Identifies terms and concepts from the UMLS Metathesaurus using dictionary-based and bag-of-words with normalized terms approaches.

Descriptor location: ae/annotator/DetectConcepts.xml

- **biomedicus.v2.DictionaryTerm** - a span of text with one more concepts
- **biomedicus.v2.UmlsConcept** - a concept in the UMLS Metathesaurus
  - sui: String - the UMLS string unique identifier
  - cui: String - the UMLS concept unique identifier
  - tui: String - the UMLS type unique identifier
  - source: String - the source vocabulary in the UMLS the concept comes from
  - confidence: Double - a score for the confidence in this concept label, currently only used to denote method of detection: 1 - direct phrase match, .6 - case insensitive phrase match, .3 - norm bag of words match

## Modifiers

Identifies historical, negation and probable modifications to terms using a rule set and simple proximity tests.

Descriptor location: ae/annotator/DetectModifiers.xml

- **biomedicus.v2.Probable** - indicates a term is uncertain
  - cueTerms: List<ModificationCue> - the cue or cues that triggered this modification
- **biomedicus.v2.Historical** - indicates a term happened at some point in the past
  - cueTerms: List<ModificationCue> - the cue or cues that triggered this modification
- **biomedicus.v2.Negated** - indicates a term is negated
  - cueTerms: List<ModificationCue> - the cue or cues that triggered this modification
- **biomedicus.v2.ModificationCue** - the cue word that triggered labeling of modifications

# Measures Pipeline 

New in 2.0.

Components
- [Numbers](#numbers)
- [Number Ranges](#number-ranges)
- [Indefinite Quantifier Cues](#indefinite-quantifier-cues)
- [Quantifiers](#quantifiers)
- [Standalone Quantifiers](#standalone-quantifiers)
- [Time Units](#time-units)
- [Time Frequency Units](#time-frequency-units)

## Numbers

Uses the [biomedicus-measures](https://github.org/nlpie/biomedicus-measures) rule-based number detector to detect and normalize instances of numbers in text either in English numerals or decimal numerals.

Descriptor location: ae/annotator/measures/DetectNumbers.xml

- **biomedicus.v2.Number** - a number in text
  - numerator: String - BigDecimal serialized string of the number's numerator
  - denominator: String - BigDecimal serialized string of the number's denominator
  - numberType: NumberType - an enum representing whether the number is cardinal, ordinal, a fraction, or a decimal

## Number Ranges

Uses a set of rules to detect value ranges between two numbers.

Descriptor location: ae/annotator/measures/NumberRangeLabeler.xml

- **biomedicus.v2.NumberRange**
  - lower: BigDecimal/String - the lower bound of the number range
  - upper: BigDecimal/String - the upper bound of the number range

## Indefinite Quantifier Cues

Detects words that indicate a value less than, more than, around a number or a some fuzzy indefinite quantity.

Descriptor location: ae/annotator/measures/IndefiniteQuantifierDetector.xml

- **biomedicus.v2.IndefiniteQuantifierCue**
  - type: String - either LEFT, RIGHT, or LOCAL for values less than, greater than, or around a number
- **biomedicus.v2.FuzzyValue** - a fuzzy indefinite quantity like "some", "many", "a few", "a couple"

## Quantifiers

Creates quantifiers from a ruleset including an optional indefinite quantifier cue and a number, number range, or fuzzy value. 

Descriptor location: ae/annotator/measures/QuantifierDetector.xml

- **biomedicus.v2.Quantifier** 

## Standalone Quantifiers

Detects words that are quantifiers on their own like "few", "heavy", "minimal", "significant". Unlike Quantifiers above these generally do not have a unit of measure attached.

Descriptor location: ae/annotator/measures/StandaloneQuantifierDetector.xml

- **biomedicus.v2.StandaloneQuantifier**



Detects words that stand on their own as quantifiers


