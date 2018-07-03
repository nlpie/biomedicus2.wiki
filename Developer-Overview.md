## Getting started

BioMedICUS is written in the Java (JDK 8) and Kotlin (1.2) languages and runs on the JVM. You should be familiar with Java or both of these languages. BioMedICUS uses the [Apache UIMA framework](https://uima.apache.org/) as its backend. You can find documentation for the version of UIMA that BioMedICUS uses [here](https://uima.apache.org/d/uimaj-2.10.2/index.html). You should be familiar with how UIMA descriptors and pipelines work.

### Project structure

BioMedICUS uses Maven as its build system and uses Maven convention for project structure. You can find more information about maven [here](https://maven.apache.org/guides/getting-started/index.html). BioMedICUS is split into a number of modules each in a subdirectory in the project's root directory:

- nlpengine: Processing framework interfaces, core type system interfaces. Things that could be generalized to any NLP system.
- biomedicus-core: Majority of processing components and logic for labeling types on text. The BioMedICUS "System".
- biomedicus-rtf: Code for parsing RTF text.
- biomedicus-uima: Code for running biomedicus using the UIMA framework.
- biomedicus-distribution: Configuration and resources for packaging all of the above into distributions / installations.

Furthermore, BioMedICUS has a number of maven artifacts that are either dependencies of BioMedICUS, or depend on it:

*Dependencies*:
- biomedicus-measures: https://github.com/nlpie/biomedicus-measures. Code for normalizing numbers in text and for detecting words that are unit of measurement words.
- biomedicus-tokenizer: https://github.com/nlpie/biomedicus-tokenizer. Code for tokenizing text according to PTB rules.

*Depend on biomedicus*:
- biomedicus-gpl: https://github.com/nlpie/biomedicus-gpl. GPL licensed extensions to the BioMedICUS project. Components that make use of features of Stanford CoreNLP, which is GPL licensed.

### Recommended IDE

The recommended IDE to work with BioMedICUS is IntelliJ IDEA. IntelliJ IDEA is developed by JetBrains, who also develop the Kotlin language, which BioMedICUS uses. There is a free Community Edition available [here](https://www.jetbrains.com/idea/download/). BioMedICUS should work with minimal configuration with the IntelliJ IDEA Java IDE. Open "New Project from existing sources" or "Import Project", browse to the root biomedicus folder and select "Import project from external model" and select "Maven". The rest of the dialogs should use correct default settings.

### Code conventions

BioMedICUS uses the [Java Google Style Guide](https://google.github.io/styleguide/javaguide.html) and JetBrain's Standard Kotlin [Coding Conventions](https://kotlinlang.org/docs/reference/coding-conventions.html)

## Next Steps

### Information about the BioMedICUS System

- [[Pipeline Components]] - the components that are currently in the BioMedICUS system and locations of their code and descriptors.
- [[Data Structures and Type System]] - the default data structures for storing text and the labels on that text.
- [[System and Modules]] - the structure of code and how it gets included in the overall BioMedICUS system.
- [[Adding a type]] - how to add new label types to the BioMedICUS type system.
- [[Processing Components]] - general information about processing components and examples of how to add new processing components.
- [[Configuration and Settings]] - how to configure BioMedICUS and BioMedICUS pipeline components.