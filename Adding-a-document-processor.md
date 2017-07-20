In order to process documents, we make an implementation of the DocumentProcessor interface.
```
import edu.umn.biomedicus.framework.DocumentProcessor;

class DictionaryConceptRecognizer implements DocumentProcessor {
    @Override
    public void process(Document document) throws DocumentProcessingException {
        TextView systemView = StandardViews.getSystemView(document);
        for (Label<Sentence> sentence : systemView.getLabelIndex(Sentence.class)) {
	    // code for finding concepts in sentences …
        }
    }

}
```
Here you can see we have made a class called DictionaryConceptRecognizer which implements the DocumentProcessor interface. For each document, this class is instantiated once and the process() method is called to perform processing.

Running our document processor in UIMA
--------------------------------------
In order to run our document processor, we create an annotation engine descriptor. There is a template for the annotation engine descriptor located at biomedicus-distribution/src/main/templates/DocumentProcessorAnnotator.xml. Copy this descriptor to distribution/src/main/resources/ae/annotator, the standard place for AE descriptors in BioMedICUS and give it a name describing your document processor. Edit the fields on the descriptor, putting the full class name like edu.umn.biomedicus.processing.DictionaryConceptRecognizer into the documentProcessor configuration parameter setting value. This AE can then be imported into a CPE or loading in the CPM configurator like any other analysis engine.

Parameterizing the document processor
=====================================
Parameters can be injected into the processor by defining them in the descriptor, or in the config/biomedicusConfiguration.yml file. Settings in the descriptor take precedence over settings defined in biomedicusConfiguration.yml. 

```
class DictionaryConceptRecognizer implements DocumentProcessor {

    private final String aSetting;

    @Inject
    DictionaryConceptRecognizer(@ProcessorSetting("concepts.aSetting") String aSetting) {
      this.aSetting = aSetting;
    }

    @Override
    public void process(Document document) throws DocumentProcessingException {
        TextView systemView = StandardViews.getSystemView(document);
        for (Label<Sentence> sentence : systemView.getLabelIndex(Sentence.class)) {
	    // code for finding concepts in sentences …
        }
    }

}
```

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

    DictionaryConcept getConceptForSentence(Label<Sentence> sentence) {
	// code for getting concepts
    }
}
```
Here we have created a model class called UmlsConceptDictionary. You can see that it is annotated with the @Singleton annotation, meaning that it will be instantiated once per application run and stored for when it is needed. We can then inject that UmlsConceptDictionary back into any DocumentProcessor classes that need it. Guice will recognize that DictionaryConceptRecognizer needs UmlsConceptDictionary and will automatically inject the instance of that class.

```
class DictionaryConceptRecognizer implements DocumentProcessor {
    private final UmlsConceptDictionary umlsConceptDictionary;
    
    @Inject
    DictionaryConceptRecognizer(UmlsConceptDictionary umlsConceptDictionary) {
        this.umlsConceptDictionary = umlsConceptDictionary;
    }

    @Override
    public void process(Document document) throws DocumentProcessingException {
        TextView systemView = StandardViews.getSystemView(document);
        Labeler<DictionaryConcept> conceptLabeler = systemView.getLabeler(DictionaryConcept.class);
        for (Label<Sentence> sentence : systemView.getLabelIndex(Sentence.class)) {
            conceptLabeler.value(umlsConceptDictionary.getConceptForSentence(sentence)).label(sentence);
        }
    }
}
```

Engineering for parallelism
---------------------------
The DocumentProcessor pattern is designed to localize state to the processing of a single document. Because instances of DocumentProcessor are not shared between Document objects that they process, any state stored in the class will not affect the processing of other documents. Do not circumvent this by mutating Singleton resource models or using static fields to store data. If you need to maintain state between documents, look to the edu.umn.biomedicus.framework.Aggregator class.
