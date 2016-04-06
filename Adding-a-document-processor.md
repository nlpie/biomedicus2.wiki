In order to process documents, we make an implementation of the DocumentProcessor interface.
```
import edu.umn.biomedicus.common.DocumentProcessor;

@DocumentScoped
class DictionaryConceptRecognizer implements DocumentProcessor {
    private final Document document;
    @Inject
    DictionaryConceptRecognizer(Document document) {
        this.document = document; 
    }

    @Override
    public void process() throws DocumentProcessingException {
        for (Sentence sentence : document.getSentences()) {
	    // code for finding concepts in sentences …
        }
    }

}
```
Here you can see we have made a class called DictionaryConceptRecognizer which implements the DocumentProcessor interface. The class is annotated with DocumentScoped, this is an annotation for Guice, our dependency injector. Document scoping means that Guice will instantiate this class once per document. The constructor is annotated with Inject, this is the clue for Guice to automatically inject the document argument into this constructor when the class is instantiated.


Running our document processor in UIMA
--------------------------------------
In order to run our document processor, we create an annotation engine descriptor. There is a template for the annotation engine descriptor located at distribution/src/main/templates/DocumentProcessorAnnotator.xml. Copy this descriptor to distribution/src/main/resources/ae/annotator, the standard place for AE descriptors in BioMedICUS and give it a name describing your document processor. Edit the fields on the descriptor, putting the full class name like edu.umn.biomedicus.processing.DictionaryConceptRecognizer into the documentProcessor configuration parameter setting value. This AE can then be imported into a CPE or loading in the CPM configurator like any other analysis engine.

Parameterizing the document processor
=====================================
In order to add parameters to the document processor, we have two options. First, we can add parameters in the Descriptor above, and retrieve them by injecting the edu.umn.biomedicus.application.ProcessorSettings class. Second, we can add the parameters to the biomedicus configuration and retrieve them by injecting the edu.umn.biomedicus.application.BiomedicusConfiguration class.

Injecting dependencies into DocumentProcessors
----------------------------------------------
Because document processors are instantiated once per document, it may be necessary to load large models only once per application.
```
@Singleton
class UmlsConceptDictionary {

    @Inject
    UmlsConceptDictionary() throws IOException {
        // code for loading model
    }

    Concept getConceptForSentence(Sentence sentence) {
	// code for getting concepts
    }
}
```
Here we have created a model class called UmlsConceptDictionary. You can see that it is annotated with the Singleton annotation, meaning that it will be instantiated once per application run. We can then inject that UmlsConceptDictionary back into our DocumentProcessor. Guice will recognize that DictionaryConceptRecognizer needs UmlsConceptDictionary and will automatically inject the instance of that class.

```
@DocumentScoped
class DictionaryConceptRecognizer implements DocumentProcessor {
    private final Document document;
    private final UmlsConceptDictionary umlsConceptDictionary;
    @Inject
    DictionaryConceptRecognizer(Document document, 
                                UmlsConceptDictionary umlsConceptDictionary) {
        this.document = document; 
        this.umlsConceptDictionary = umlsConceptDictionary;
    }

    @Override
    public void process() throws DocumentProcessingException {
        for (Sentence sentence : document.getSentences()) {
            document.createConcept(umlsConceptDictionary.getConceptForSentence(sentence));
        }
    }
}
```
