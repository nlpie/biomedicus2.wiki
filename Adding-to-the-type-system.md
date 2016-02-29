Creating core interface
------------------------

The first step in creating types is to add core model interfaces. In biomedicus, it is standard to add these core types to the edu.umn.biomedicus.model packages in the biomedicus-core module (located at biomedicus-core/src/main/java/edu/umn/biomedicus/model). These interfaces are used in processors to make them independent of the underlying storage method.
```
#!java
public interface Section extends TextSpan {
    String getSectionTitle();
}

```
Above is an example for an interface for sections. Here sections have one property: section title. The interface extends TextSpan which is a span of a text within a document and is the equivalent of Uima's Annotation type in biomedicus.

Add accessors to the Document interface
---------------------------------------
In order to access sections, we add methods to the edu.umn.biomedicus.model.text.Document interface.
```
#!java
public interface Document {
    ...
    Iterable<Section> getSections();

    void createSection(Span span, String sectionTitle);
    ...
}

```
This is a method that will be implemented in order to get an Iterable of the sections for each document. Next, to the AbstractDocument abstract class in the same package, add a stub implementation.
```
#!java

public abstract class AbstractDocument implements Document {
    ...
    public Iterable<Section> getSections() {
        throw new UnsupportedOperationException();
    }

    void createSection(Span span, String sectionTitle) {
        throw new UnsupportedOperationException();
    }
    ...
}
```
Adding to the UIMA type system
------------------------------

Next we will define all of the data that we need to store in the UIMA type system. The type system descriptor for biomedicus is located at [biomedicus/biomedicus-uima/src/main/resources/edu/umn/biomedicus/types/TypeSystem.xml](https://bitbucket.org/nlpie/biomedicus/src/develop/biomedicus-uima/src/main/resources/edu/umn/biomedicus/types/TypeSystem.xml?at=develop&fileviewer=file-view-default). 
```
#!xml
<typeSystemDescription>
    <types>
        ...
        <typeDescription>
            <name>edu.umn.biomedicus.type.SectionAnnotation</name>
            <description>A document section</description>
            <supertypeName>uima.tcas.Annotation</supertypeName>
            <features>
                <featureDescription>
                    <name>sectionTitle</name>
                    <description>Title of the section</description>
                    <rangeTypeName>uima.cas.String</rangeTypeName>
                </featureDescription>
            </features>
        </typeDescription>
        ...
    </types>
<typeSystemDescription
```
This will create a UIMA type which stores the data for the section. After completing this part compile the project in order to ensure the UIMA JCas cover classes are generated.

Creating UIMA Adapters
----------------------

The UIMA adapters for your types will be responsible for bridging the UIMA generated JCas types and the core model interfaces. The first part is to create an adapter class in the edu.umn.biomedicus.uima.adapter [biomedicus-uima/src/main/java/edu/umn/biomedicus/uima/adapter](https://bitbucket.org/nlpie/biomedicus/src/develop/biomedicus-uima/src/main/java/edu/umn/biomedicus/uima/adapter/) package:
```
#!java
class SectionAdapter extends AnnotationAdapter<SectionAnnotation> implements Section {
    SectionAdapter(JCas jCas, SectionAnnotation annotation) {
        super(jCas, annotation);
    }

    @Override
    public String getSectionTitle() {
        return getAnnotation().getSectionTitle();
    }
}
```
This is a subclass of the class AnnotationAdapter which implements our Section interface and wraps the UIMA SectionAnnotation. The next step is adding implementations of our document methods:
```
#!java
@DocumentScoped
class JCasDocument extends AbstractDocument {
    ...
    @Override
    public void createSection(Span span, String sectionTitle) {
        SectionAnnotation sectionAnnotation = new SectionAnnotation(systemView, span.getBegin(), span.getEnd());
        sectionAnnotation.setSectionTitle(sectionTitle);
        sectionAnnotation.addToIndexes();
    }


    @Override
    public Iterable<Section> getSections() {
        return new Iterable<Section>() {
            @Override
            public Iterator<Section> iterator() {
                Function<Annotation, Section> mapper = (annotation) -> new SectionAdapter(systemView, (SectionAnnotation) annotation);
                return new FSIteratorAdapter<>(systemView.getAnnotationIndex(SectionAnnotation.type), mapper);
            }
        };
    }
    ...
}
```
Above is the implementation of our Document methods. The getSections makes use of the class FSIterator adapter, whcih uses an AnnotationIndex and a mapper to return an iterator. The iterable that it returns is just a anonymous class which creates this iterator. 
