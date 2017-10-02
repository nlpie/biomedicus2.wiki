# Data structures

Biomedicus uses 3 data structures to represent the information associated with a Document:

- Document: A container object, contains text views and metadata related to the document itself.
- TextView: All, or a portion, of text from a document and label indexes for labels on that text.
- LabelIndex: All the labels of a specific label type for a text view.

In addition there is the ```Labeler``` type, which is used to place new labels on a label index. A labeler for any given type should only be used in a pipeline by a single processor. Label indices and any of the data they contain should not be changed once they have been created by the processor responsible for computing them.

# Data types

The important framework types for the labeling system are:

- Label: A generalized association of a java type onto a location in text.
- Span: A concrete location in text, this type is final and immutable and is useful for storing a location in text, a begin-end tuple, in data structures that use ```equals()``` and ```hashCode()``` like Hash Maps.