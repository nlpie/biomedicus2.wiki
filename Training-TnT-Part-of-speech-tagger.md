## Training the TnT Part-of-speech Tagger

### Pre-requisites
BioMedICUS trains the Part of speech tagger using the Sentence, ParseToken, and PartOfSpeechTag types to train a part-of-speech tagger. These types can be provided in one of two ways:
- UIMA XMI Serialized files containing documents containing those types and read using desc/cr/XmiCollectionReader.xml
- PTB formatted files. BioMedICUS will create those types when PTB-formatted files are read using desc/cr/PtbDocumentSource.xml

### Training

To train BioMedICUS uses a UIMA pipeline including a collection reader / source of the documents above, and then desc/ae/training/TntModelTrainer.xml on the pipeline.

### Data

- trigram.yml: A yaml file consisting of hierarchical maps of pos caps (part of speech capitalizations) to other pos caps representing pos cap trigram transition probabilities.
- wordMetadata.yml: Metadata about the different word models.
- words: Word models consistenting of two different types of models
  - Known word models: consisting of a *-candidates and a *-words tables. The candidates table is a mapping from the UTF-8 bytes of the candidates word String to an array of the byte-serialized Integer of each PartOfSpeech  (edu.umn.biomedicus.common.types.syntax.PartOfSpeech) ordinal. The words table is a mapping from the part-of-speech ordinal bytes concatenated with the word String bytes to a byte-serialized Double of the probability.
  - Suffix models: A mapping from part-of-speech ordinal bytes concatenated with the suffix String bytes to a byte-serialized Double of the probability.
  
  For more information see source code [RocksDbDataStoreFactory](https://github.com/nlpie/biomedicus/blob/966586f05bf4e15eb1c49613d5c9eb125f5df999/biomedicus-core/src/main/java/edu/umn/biomedicus/tnt/RocksDbDataStoreFactory.java).