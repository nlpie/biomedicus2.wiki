BioMedICUS contains a term index consisting of words found in the specialist lexicon and UMLS. The word index is located by default in the MapDB database vocabulary.db located in the data distribution.

On startup, BioMedICUS loads these words into a edu.umn.biomedicus.common.terms.TermIndex instance and then stores it in the injectable Singleton edu.umn.biomedicus.vocabulary.Vocabulary.

Tokens are labeled with both the index of the word if found in the text, and the index of the normal form.