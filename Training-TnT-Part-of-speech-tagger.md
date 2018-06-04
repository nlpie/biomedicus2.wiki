## Training the TnT Part-of-speech Tagger

### Pre-requisites
BioMedICUS trains the Part of speech tagger using the Sentence, ParseToken, and PartOfSpeechTag types to train a part-of-speech tagger. These types can be provided in one of two ways:
- UIMA XMI Serialized files containing documents containing those types and read using desc/cr/XmiCollectionReader.xml
- PTB formatted files. BioMedICUS will create those types when PTB-formatted files are read using desc/cr/PtbDocumentSource.xml