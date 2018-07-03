## Processing Data Structures

![Biomedicus data structures](https://nlpie.github.io/biomedicus/doc/data-structures.png)

Above we can see in blue boxes all of the data structure types that can be created from a single source piece of text. 

* **Artifact** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-artifact/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/Artifact.html)): The top level data structure, responsible for containing metadata about the source piece of text as well as any documents containing the source text or related text.
* **Metadata** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-metadata/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/Metadata.html)): An interface that Artifacts and Documents implement that contains a string -> string map shared by an Artifact and all of its Documents for storing metadata shared by source piece of text and all of the data structures created from it.
* **Document** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-document/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/Document.html)): A piece of text, either a source text itself or some kind of related text, and all of the Labels / Annotations on that text. Examples of related text where multiple documents would be required are translations, associated text from the same record, or gold standard labeled data. 
* **Label** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-label/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/Label.html)): The interface for a range of text labeled with data about the text. Implemented as concrete subclasses like Sentence or ParseToken. Labels have two types:
  - Default: can be overlapping
  - Distinct: no overlaps allowed (like for sentences, tokens, paragraphs, etc.)
* **Labeler** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-labeler/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/Labeler.html)): A class for creating labels of a specific type on a Document.
* **LabelIndex** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-label-index/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/LabelIndex.html)): All of the labels of a specific type that have been attached to the document previously by a labeler in a pipeline component. A large number of methods for iterating those labels in different ways. Label indexes cannot be modified after the component that creates them using labeler. They are implemented in different ways depending on whether the label is a default type or a distinct type.

### Other Types
* **TextRange** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-text-range/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/TextRange.html)): Interface for types to implement when they are relevant to some range / span of a text.
* **Span** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-span/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/Span.html)): A concrete implementation of TextRange that only contains the range itself.

### Standard implementations
* **StandardArtifact** ([dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-standard-artifact/index.html) [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/StandardArtifact.html)): An implementation of Artifact that stores all Metadata, Document, and Label data on the JVM heap.
* **StandardLabelIndex** and **DistinctLabelIndex**: The default implementations of LabelIndex which are each backed by an immutable sorted array of Labels.
* **StandardLabeler**: Uses an unsorted ArrayList to store added Labels. When a LabelIndex of the same type is created to access the Labels, the array is sorted and at that point no more Labels can be added.

## Adding and Retrieving documents from Artifact:

Documents have immutable text and are created using a method which takes a name and the document text on the Artifact. Once the document has been created the text cannot be changed in order to prevent conflicts between the labels added to the document and the text of the document.

*Java*:

~~~java
public void run(Artifact artifact) {
  String someText = "This is an attachment to our original source that created the artifact.";
  Document document = artifact.addDocument("Attachment", someText);
}
~~~

Once Documents have been created they can be retrieved from the Artifact using their name:

*Java*:

~~~java
public void run(Artifact artifact) {
  // this will be the document we added to the Artifact in the task above.
  Document document = artifact.getDocuments().get("Attachment");
}
~~~

## Labeler and LabelIndex Usage 

Labelers are designed so that you will have one pipeline component that is responsible for labeling one or more types, and after that pipeline component is finished the label index for that type is locked and cannot be modified. This is so that:
- A clear dependency path is established between components and telling which component data came from is easier. This simplifies debugging and opens up the possibility of parallelized downstream processing.
- Prevents bugs from conflicts introduced by modifying indexes and labels when previous components may have already used the labels.

### Labeler
To use a Labeler we retrieve the Labeler from the Document with the type of label. Then we create the label and use the addLabel method to add it to the Document.

*Java*:

~~~java
public void run(Document document) {
  Labeler<Sentence> labeler = document.labeler(Sentence.class);
  Sentence sentence = new Sentence(0, 20);
  labeler.add(sentence);
  // Or
  new Sentence(0, 20).addTo(labeler);
}
~~~

*Kotlin*:

~~~kotlin
import edu.umn.nlpengine.labeler

fun run(document: Document) {
  val labeler = document.labeler<Sentence>();
  labeler.add(Sentence(0, 20))
}
~~~


### LabelIndex

We retrieve LabelIndexes in the same way as Labelers above.

*Java*:

~~~java
public void run(Document document) {
  LabelIndex<Sentence> sentences = document.labelIndex(Sentence.class);
  LabelIndex<ParseToken> tokens = document.labelIndex(ParseToken.class);
  for (Sentence sentence : sentences) {
    LabelIndex<ParseToken> tokensInSentence = tokens.insideSpan(sentence);
    for (ParseToken token : tokensInSentence) {
      // do something with sentence tokens
    }
  }
}
~~~

*Kotlin*:

~~~kotlin
import edu.umn.nlpengine.labelIndex

fun run(document: Document) {
  val sentences = document.labelIndex<Sentence>()
  val tokens = document.labelIndex<ParseToken>()
  for (sentence in sentences) {
    for (token in tokens.insideSpan(sentence)) {
      // do something with tokens
    }
  }
}
~~~

LabelIndexes implement a [Collection](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-collection/index.html) of their type, have methods for retrieving a [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html) view of the type and have a number of methods that are specific to ranges of text for retrieving subsets of the index and iterating. More information can be found in the [dokka](https://nlpie.github.io/biomedicus/doc/dokka/nlpengine/edu.umn.nlpengine/-label-index/index.html) or [javadoc](https://nlpie.github.io/biomedicus/doc/javadoc/nlpengine/edu/umn/nlpengine/LabelIndex.html) API documentation.