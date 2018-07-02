## Conceptual overview

BioMedICUS has two ways of processing documents in the pipeline. Both ways have Artifact variants, and Document variants, which use a configuration parameter to work on a specific document of the Artifact.

The first way is implementing the DocumentTask and ArtifactTask interfaces:

~~~Kotlin
/**
 * An operation to be run once on one of the [Document] objects on each [Artifact] in the pipeline.
 * One instance is created per [Artifact] and [run] is called exactly once per instance.
 */
interface DocumentTask  {
    /**
     * Performs the processing on the [document] this operation is responsible for processing.
     */
    fun run(document: Document)
}
~~~

The second way is implementing the DocumentsProcessor and ArtifactsProcessor interfaces:

~~~Kotlin
/**
 * Responsible for performing processing on a [Document] from every [Artifact] in
 * the pipeline. Is instantiated once, globally, and [process] is called for every [Artifact],
 * potentially from multiple threads. Implementations are responsible for thread-safety in the
 * [process] method.
 */
interface DocumentsProcessor {
    /**
     * Performs processing on one of the [Document] in the collection of [Artifact] objects being
     * processed.
     */
    fun process(document: Document)

    /**
     * Called once all the [Artifact] objects in the collection are finished processing.
     */
    fun done() {}
}
~~~

### Tasks

The *Task classes are created/instantiated once per Artifact/Document, run is called with that Artifact/Document, and then discarded. This allows us to isolate scope for the Artifact/Document and makes concurrency easy. A class and its run method will only be called on one Artifact/Document at any time.

![Tasks Figure](https://nlpie.github.io/biomedicus/doc/tasks.png)

By default you should use task because it will prevent any bugs from data leaking between Artifacts.

### Processors

The *Processor classes are created/instatiated once per pipeline run, and process is called on every Artifact/Document, potentially by more than one thread at a time. This means that the developer is responsible for managing concurrency in the class implementation.

![Processors Figure](https://nlpie.github.io/biomedicus/doc/processors.png)

Processors are useful when
- You need to collect information from multiple Artifacts.
- You need to do processing after the entire pipeline is complete.
- You need to share a resource between multiple processors and do not want to use a singleton resource.

## Task Example
### Java
~~~Java
import edu.umn.biomedicus.sentences.Sentence;
import edu.umn.nlpengine.Document;
import edu.umn.nlpengine.DocumentTask;
import javax.annotation.Nonnull;

public class ExampleJavaTask implements DocumentTask {
  @Override
  public void run(@Nonnull Document document) {
    for (Sentence sentence : document.labelIndex(Sentence.class)) {
      if ("something".contentEquals(sentence.getCoveredText())) {
        // do something
      }
    }
  }
}
~~~

### Kotlin

~~~Kotlin
import edu.umn.biomedicus.sentences.Sentence
import edu.umn.nlpengine.Document
import edu.umn.nlpengine.DocumentTask
import edu.umn.nlpengine.labelIndex

class ExampleKotlinTask : DocumentTask {
    override fun run(document: Document) {
        for (sentence in document.labelIndex<Sentence>()) {
            val coveredText = sentence.coveredText ?: error("no covered text")
            if ("something".contentEquals(coveredText)) {
                // do something
            }
        }
    }
}
~~~

## Running our document processor in UIMA

In order to run our document processor, we create an annotation engine descriptor. There is a template for the annotation engine descriptor located at 

    biomedicus-distribution/src/main/templates/DocumentPipelineComponent.xml. 

Copy this descriptor to 

    distribution/src/main/resources/ae/annotator

This is the standard place for AE descriptors in BioMedICUS. Give it a name describing your document processor. Edit the fields on the descriptor, putting the full class name, like ```edu.umn.biomedicus.ExampleKotlinTask``` into the pipelineComponent configuration parameter setting value. After BioMedICUS is built, the descriptor will be in the desc/ directory and can then be imported into a CPE or loaded in the CPM configurator like any other analysis engine.

## Paramaterization
Parameters can be injected into the processor by defining them in the descriptor, or in the ```config/biomedicusConfiguration.yml``` file (Located at ```biomedicus-core/src/main/resources/biomedicusConfiguration.yml``` before building). Settings in the descriptor take precedence over settings defined in biomedicusConfiguration.yml. 


## Java

~~~Java
import edu.umn.biomedicus.annotations.ComponentSetting;
import edu.umn.biomedicus.sentences.Sentence;
import edu.umn.nlpengine.Document;
import edu.umn.nlpengine.DocumentTask;
import javax.annotation.Nonnull;
import javax.inject.Inject;

public class ExampleJavaTask implements DocumentTask {

  private final boolean doSomething;

  @Inject
  ExampleJavaTask(@ComponentSetting("example.doSomething") Boolean doSomething) {
    this.doSomething = doSomething;
  }

  @Override
  public void run(@Nonnull Document document) {
    for (Sentence sentence : document.labelIndex(Sentence.class)) {
      if ("something".contentEquals(sentence.getCoveredText()) && doSomething) {
        // do something
      }
    }
  }
}
~~~

### Kotlin
~~~kotlin

import edu.umn.biomedicus.annotations.ComponentSetting
import edu.umn.biomedicus.sentences.Sentence
import edu.umn.nlpengine.Document
import edu.umn.nlpengine.DocumentTask
import edu.umn.nlpengine.labelIndex
import javax.inject.Inject

class ExampleKotlinTask @Inject constructor(
    @ComponentSetting("example.doSomething") val doSomething: Boolean
): DocumentTask {
    override fun run(document: Document) {
        for (sentence in document.labelIndex<Sentence>()) {
            val coveredText = sentence.coveredText ?: error("no covered text")
            if (doSomething && "something".contentEquals(coveredText)) {
                // do something
            }
        }
    }
}
~~~

### Configuring in biomedicusConfiguration.yml
```yaml
...
settings:
  ...
  example:
    doSomething: Yes
  ...
```

### Configuring in the descriptor

```xml
<analysisEngineDescription>
  ...
  <analysisEngineMetadata>
    ...
    <configurationParameters>
      <configurationParameter>
        <name>example.doSomething</name>
        <type>Boolean</type>
      </configurationParameter>
      ...
    </configurationParameters>
    <configurationParameterSettings>
      <!-- defining a default value -->
      <nameValuePair>
        <name>example.doSomething</name>
        <value>
          <boolean>true</boolean>
        </value>
      </nameValuePair>
    ...
  </analysisEngineMetadata>
  ...
</analysisEngineDescription>