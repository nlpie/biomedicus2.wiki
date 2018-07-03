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

## Running our component in UIMA

In order to run our component, we create an annotation engine descriptor. There is a template for the annotation engine descriptor located at 

    biomedicus-distribution/src/main/templates/DocumentPipelineComponent.xml. 

Copy this descriptor to 

    distribution/src/main/resources/ae/annotator

This is the standard place for AE descriptors in BioMedICUS. Give it a file name describing your component. Edit the fields on the descriptor, putting the full class name, like ```edu.umn.biomedicus.ExampleKotlinTask``` into the pipelineComponent configuration parameter setting value. After BioMedICUS is built, the descriptor will be in the desc/ directory and can then be imported into a CPE or loaded in the CPM configurator like any other analysis engine.

## Paramaterization
Parameters can be injected into the processor by defining them in the descriptor, or in the ```config/biomedicusConfiguration.yml``` file (Located at ```biomedicus-core/src/main/resources/biomedicusConfiguration.yml``` before building). Settings in the descriptor take precedence over settings defined in biomedicusConfiguration.yml. 

## Injecting settings in Java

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

### Injecting settings in Kotlin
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
~~~yaml
...
settings:
  ...
  example:
    doSomething: Yes
  ...
~~~

### Configuring in the descriptor

~~~xml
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
~~~

## Shared resources

During development there may be some kind of processing that requires a shared resources, between multiple tasks of the same class, or between multiple tasks/processors of different classes. In order to only load this resource once, we use a global ```@Singleton``` object which our dependency injection framework will automatically create and load into any classes that need it.

### Java

~~~java
import edu.umn.biomedicus.annotations.Setting;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import javax.inject.Inject;
import javax.inject.Singleton;

@Singleton
public class ExampleJavaResource {

  private final List<String> values;

  public ExampleJavaResource(List<String> values) {
    this.values = values;
  }

  @Inject
  public ExampleJavaResource(@Setting("example.valuesFile") Path valuesFile) throws IOException {
    this(Files.readAllLines(valuesFile));
  }

  public boolean isInValues(CharSequence cs) {
    return values.stream().anyMatch(s -> s.contentEquals(cs));
  }
}
~~~

### Kotlin
~~~kotlin
@Singleton
class ExampleKotlinResource(val values: List<String>) {
    @Inject constructor(
        @Setting("example.valuesFile") valuesFile: Path
    ) : this(Files.readAllLines(valuesFile))

    fun isInValues(cs: CharSequence): Boolean {
        return values.any { it.contentEquals(cs) }
    }
}
~~~

### Injecting resources using Java

~~~java
import edu.umn.biomedicus.annotations.ComponentSetting;
import edu.umn.biomedicus.sentences.Sentence;
import edu.umn.nlpengine.Document;
import edu.umn.nlpengine.DocumentTask;
import javax.annotation.Nonnull;
import javax.inject.Inject;

public class ExampleJavaTask implements DocumentTask {

  private final boolean doSomething;
  private final ExampleJavaResource resource;

  @Inject
  ExampleJavaTask(
      @ComponentSetting("example.doSomething") Boolean doSomething,
      ExampleJavaResource resource
  ) {
    this.doSomething = doSomething;
    this.resource = resource;
  }

  @Override
  public void run(@Nonnull Document document) {
    for (Sentence sentence : document.labelIndex(Sentence.class)) {
      if (doSomething && resource.isInValues(sentence.getCoveredText())) {
        // do something
      }
    }
  }
}
~~~

### Injecting resources using Kotlin

~~~kotlin
class ExampleKotlinTask @Inject constructor(
    @ComponentSetting("example.doSomething") val doSomething: Boolean,
    val resource: ExampleKotlinResource
) : DocumentTask {
    override fun run(document: Document) {
        for (sentence in document.labelIndex<Sentence>()) {
            val coveredText = sentence.coveredText ?: error("no covered text")
            if (doSomething && resource.isInValues(coveredText)) {
                // do something
            }
        }
    }
}
~~~

## Descriptor Examples

### Full Descriptor
~~~xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
  ~ Copyright (c) 2018 Regents of the University of Minnesota.
  ~
  ~ Licensed under the Apache License, Version 2.0 (the "License");
  ~ you may not use this file except in compliance with the License.
  ~ You may obtain a copy of the License at
  ~
  ~     http://www.apache.org/licenses/LICENSE-2.0
  ~
  ~ Unless required by applicable law or agreed to in writing, software
  ~ distributed under the License is distributed on an "AS IS" BASIS,
  ~ WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  ~ See the License for the specific language governing permissions and
  ~ limitations under the License.
  -->

<analysisEngineDescription xmlns="http://uima.apache.org/resourceSpecifier">
  <frameworkImplementation>org.apache.uima.java</frameworkImplementation>
  <primitive>true</primitive>

  <!-- Do not change this -->
  <annotatorImplementationName>
    edu.umn.biomedicus.uima.adapter.PipelineComponentUimaAdapter
  </annotatorImplementationName>
  <!-- Biomedicus pipeline components are all run using this annotator-->

  <analysisEngineMetaData>
    <name>Example Java Task</name>
    <description>An Example Java Task Processing Component for developers</description>
    <version>${project.version}</version>
    <vendor>${organization.name}</vendor>
    <configurationParameters>
      <configurationParameter>
        <name>example.doSomething</name>
        <type>Boolean</type>
      </configurationParameter>
      <configurationParameter>
        <name>documentName</name>
        <description>The name of the document to run this processor on.</description>
        <type>String</type>
        <mandatory>true</mandatory>
      </configurationParameter>
      <configurationParameter>
        <name>pipelineComponent</name>
        <description>The pipeline component class name.</description>
        <type>String</type>
        <mandatory>true</mandatory>
      </configurationParameter>
    </configurationParameters>
    <configurationParameterSettings>
      <nameValuePair>
        <name>example.doSomething</name>
        <value>
          <boolean>true</boolean>
        </value>
      </nameValuePair>
      <nameValuePair>
        <name>documentName</name>
        <value>
          <string>Analysis</string>
        </value>
      </nameValuePair>
      <nameValuePair>
        <name>pipelineComponent</name>
        <value>
          <string>edu.umn.biomedicus.examples.ExampleJavaTask</string>
        </value>
      </nameValuePair>
    </configurationParameterSettings>
    <typeSystemDescription>
      <imports>
        <import name="edu.umn.biomedicus.types.TypeSystem"/>
      </imports>
    </typeSystemDescription>
    <typePriorities>
      <imports>
        <import name="edu.umn.biomedicus.types.TypeSystemTypePriorities"/>
      </imports>
    </typePriorities>
    <fsIndexCollection>
      <imports>
        <import name="edu.umn.biomedicus.types.IndexCollection"/>
      </imports>
    </fsIndexCollection>
    <operationalProperties>
      <modifiesCas>true</modifiesCas>
      <multipleDeploymentAllowed>true</multipleDeploymentAllowed>
      <outputsNewCASes>false</outputsNewCASes>
    </operationalProperties>
  </analysisEngineMetaData>

  <externalResourceDependencies>
    <externalResourceDependency>
      <key>guiceInjector</key>
      <description>The guice injector resource.</description>
    </externalResourceDependency>
  </externalResourceDependencies>

  <resourceManagerConfiguration>
    <externalResources>
      <externalResource>
        <name>guiceInjector</name>
        <description>The guice resource.</description>
        <customResourceSpecifier>
          <resourceClassName>
            edu.umn.biomedicus.uima.adapter.GuiceInjector
          </resourceClassName>
        </customResourceSpecifier>
      </externalResource>
    </externalResources>
    <externalResourceBindings>
      <externalResourceBinding>
        <key>guiceInjector</key>
        <resourceName>guiceInjector</resourceName>
      </externalResourceBinding>
    </externalResourceBindings>
  </resourceManagerConfiguration>
</analysisEngineDescription>
~~~