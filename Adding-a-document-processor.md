## What is a DocumentProcessor, and why do we use it?

DocumentProcessor is an interface in BioMedICUS that we use to implement all of our components that run on documents.

```java
public interface DocumentProcessor {
  void process(@Nonnull Document document) throws BiomedicusException;
}
```

When a pipeline is processing documents, for each document, it creates an instance of the implementing subclass, and then calls ```process(Document)``` on that instance exactly once, discarding the instance after that method is done.

**Why do we do this?**

- To isolate state

    In UIMA, where single instances of Annotator implementations are responsible for processing multiple documents, parallel pipelines use one instance to process all documents processed per thread. If you try to collect information into the class fields of an Annotator, it will only contain information about the documents processed by that thread. You will need to either use a resource object regardless or set multipleDeploymentAllowed to false deep inside a descriptor xml, removing per-document parallelism for that Annotator.

    The leakage of document-specific state is a large source of potential bugs, where data that is specific to one document remains in the class state between documents.

- To force developers to use external resources for IO-intensive tasks

   In UIMA, in a parallel environment, if an Annotator loads something off disk or from the network in its "initialize" method it will load that data once per thread, which could be a lot of threads on a high performance computing environment. This is not noticeable running on a single thread when testing, but will quickly use large amounts of memory in a heavily parallelized production environment. In UIMA the better option for this is using Resource object specified in the Annotator xml descriptor. We use Guice-provided singleton objects for loading external data.

The performance impact of creating short-lived objects per-document is minimal.


## Creating the DocumentProcessor class

In order to process documents, we make an implementation of the ```DocumentProcessor``` interface.

### Java

```java
import edu.umn.biomedicus.exc.BiomedicusException;
import edu.umn.biomedicus.framework.DocumentProcessor;
import edu.umn.biomedicus.sentences.Sentence;
import edu.umn.biomedicus.tokenization.ParseToken;
import edu.umn.nlpengine.Document;
import edu.umn.nlpengine.LabelIndex;
import edu.umn.nlpengine.LabeledText;
import javax.annotation.Nonnull;

public class ExampleProcessorJava implements DocumentProcessor {
  @Override
  public void process(@Nonnull Document document) throws BiomedicusException {
    // get the LabeledText that contains all of the system's work
    LabeledText text = TextIdentifiers.getSystemLabeledText(document);

    // get label indices
    LabelIndex<Sentence> sentences = text.labelIndex(Sentence.class);
    LabelIndex<ParseToken> parseTokens = text.labelIndex(ParseToken.class);

    // iterate over sentences in the document
    for (Sentence sentence : sentences) {
      // get index of all the tokens in the sentence
      LabelIndex<ParseToken> sentenceTokens = parseTokens.insideSpan(sentence);
      for (ParseToken sentenceToken : sentenceTokens) {
        if (sentenceToken.getText().equals("something")) {
          // do something
        }
      }
    }
  }
}
```

### Kotlin
```kotlin
import edu.umn.biomedicus.framework.DocumentProcessor
import edu.umn.biomedicus.sentences.Sentence
import edu.umn.biomedicus.tokenization.ParseToken
import edu.umn.nlpengine.Document

class ExampleProcessor : DocumentProcessor {
    override fun process(document: Document) {
        // get the LabeledText that contains all the system's work
        val text = TextIdentifiers.getSystemLabeledText(document)

        // get label indices
        val sentences = text.labelIndex<Sentence>()
        val tokens = text.labelIndex<ParseToken>()

        // iterate over all sentences in the document
        for (sentence in sentences) {
            // get index of all the tokens in the sentence
            val sentenceTokens = tokens.insideSpan(sentence)
            for (sentenceToken in sentenceTokens) {
                if (sentenceToken.text == "something") {
                    // do something
                }
            }
        }
    }
}
```

Here you can see we have made a class called ```ExampleProcessor``` which implements the ```DocumentProcessor``` interface. For each document that runs through the pipeline, an instance of this class is created and the ```process(Document)``` method is called once on the document to perform processing.

## Running our document processor in UIMA

In order to run our document processor, we create an annotation engine descriptor. There is a template for the annotation engine descriptor located at 

    biomedicus-distribution/src/main/templates/DocumentProcessorAnnotator.xml. 

Copy this descriptor to 

    distribution/src/main/resources/ae/annotator

This is the standard place for AE descriptors in BioMedICUS and give it a name describing your document processor. Edit the fields on the descriptor, putting the full class name, like ```edu.umn.biomedicus.ExampleProcessor``` into the documentProcessor configuration parameter setting value. After BioMedICUS is built, the descriptor will be in the desc/ directory and can then be imported into a CPE or loaded in the CPM configurator like any other analysis engine.

## Parameterizing the document processor

Parameters can be injected into the processor by defining them in the descriptor, or in the ```config/biomedicusConfiguration.yml``` file (Located at ```biomedicus-distribution/src/main/resources/config/biomedicusConfiguration.yml``` before building). Settings in the descriptor take precedence over settings defined in biomedicusConfiguration.yml. 

### In biomedicusConfiguration.yml
```yaml
...
settings:
  ...
  examples:
    settingKey: "value"
  ...
```

### In the descriptor

```xml
<analysisEngineDescription>
  ...
  <analysisEngineMetadata>
    ...
    <configurationParameters>
      <configurationParameter>
        <name>examples.settingKey</name>
        <type>String</type>
      </configurationParameter>
      ...
    </configurationParameters>
    <configurationParameterSettings>
      <!-- defining a default value -->
      <nameValuePair>
        <name>examples.settingKey</name>
        <value>
          <string>value</string>
        </value>
      </nameValuePair>
    ...
  </analysisEngineMetadata>
  ...
</analysisEngineDescription>
```


### Accessing settings from Java DocumentProcessor implementations

```java
...
public class ExampleProcessorJava implements DocumentProcessor {

  private final String setting;

  @Inject
  public ExampleProcessorJava(
           @ProcessorSetting("examples.settingKey") String setting
  ) {
    this.setting = setting;
  }
...
```

### Accessing settings from Kotlin DocumentProcessor implementations

```kotlin
...
class ExampleProcessor @Inject constructor(
        @ProcessorSetting("examples.settingKey") 
        val setting: String
) : DocumentProcessor {
...
```

## Loading and sharing resources with DocumentProcessors

Instances of ```DocumentProcessor``` are created once per document. When a processor requires external resources, a companion class that loads the data is necessary. This class will be injected by Guice into any ```DocumentProcessor``` classes that need it.

### Java

```java
@Singleton
public class SomeResource {
  private final List<String> values;

  public SomeResource(List<String> values) {
    this.values = values;
  }

  @Inject SomeResource(
            @Setting("examples.valuesPath") String valuesPath
  ) throws IOException {
    this(Files.readAllLines(Paths.get(valuesPath)));
  }

  public boolean checkSomething(String text) {
    return values.contains(text);
  }
}
```

### Kotlin
```kotlin
@Singleton
class SomeResource(val values: List<String>) {

    @Inject constructor(
            @Setting("examples.valuesPath") valuesPath: String
    ) : this(File(valuesPath).readLines())

    fun checkSomething(text: String): Boolean {
        return values.contains(text)
    }
}
```

Here we have created a model class called ```SomeResource```. You can see that it is annotated with the ```@Singleton``` annotation, meaning that it will be instantiated once per application run and stored for when it is needed by our dependency injection framework, [Google Guice](https://github.com/google/guice/wiki/Motivation). We can then inject that ```SomeResource``` into any ```DocumentProcessor``` classes that need it. This is necessary because ```SomeResource``` needs to load data off the disk and store it in memory, something that we only want to do once, even if there are many threads processing documents.

### Injecting resources using Java

```java
public class ExampleProcessorJava implements DocumentProcessor {

  private final String setting;
  private final SomeResource someResource;

  @Inject
  public ExampleProcessorJava(
      @Setting("examples.settingKey") String setting,
      SomeResource someResource
  ) {
    this.setting = setting;
    this.someResource = someResource;
  }

  @Override
  public void process(@Nonnull Document document) throws BiomedicusException {
    // get the LabeledText that contains all of the system's work
    LabeledText text = TextIdentifiers.getSystemLabeledText(document);

    // get label indices
    LabelIndex<Sentence> sentences = text.labelIndex(Sentence.class);
    LabelIndex<ParseToken> parseTokens = text.labelIndex(ParseToken.class);

    // iterate over sentences in the document
    for (Sentence sentence : sentences) {
      // get index of all the tokens in the sentence
      LabelIndex<ParseToken> sentenceTokens = parseTokens.insideSpan(sentence);
      for (ParseToken sentenceToken : sentenceTokens) {
        if (someResource.checkSomething(sentenceToken.getText())) {
          // do something
        }
      }
    }

  }
}
```

### Injecting resources using Kotlin

```kotlin
class ExampleProcessor @Inject constructor(
        @Setting("examples.settingKey") val setting: String,
        val someResource: SomeResource
) : DocumentProcessor {
    override fun process(document: Document) {
        // get the LabeledText that contains all the system's work
        val text = TextIdentifiers.getSystemLabeledText(document)

        // get label indices
        val sentences = text.labelIndex<Sentence>()
        val tokens = text.labelIndex<ParseToken>()

        // iterate over all sentences in the document
        for (sentence in sentences) {
            // get index of all the tokens in the sentence
            val sentenceTokens = tokens.insideSpan(sentence)
            for (sentenceToken in sentenceTokens) {
                if (someResource.checkSomething(sentenceToken.text)) {
                    // do something
                }
            }
        }
    }
}
```
