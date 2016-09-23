BioMedICUS uses a set of term indexes to map words, norms, and terms to integer indexes. These indexes are collectively know as the BioMedICUS vocabulary. The word indexes function as the fundamental building blocks for all other models.

### Building vocabulary from UMLS and SPECIALIST

To build the vocabulary, we use the class edu.umn.biomedicus.vocabulary.VocabularyBuilder as shown in the following command:

    java edu.umn.biomedicus.vocabulary.VocabularyBuilder -s [/path-to-SPECIALIST/LEX] \
    -u [/path-to-UMLS/2016AA/META] [output file]

The options are as follows

- -s the path to the SPECIALIST LEXICON installation
- -u the path to the UMLS Metathesaurus installation

The sole argument is the path to the output file.
