UIMA descriptors all available in the desc folder underneath the root install directory. Writers are implemented as Analysis Engines, not as CAS consumers, which gives slightly more flexibility in their use with no drawbacks.

Descriptor folders:

- ae/
  
     Base folder for analysis engines, contains aggregate analysis engines.

- ae/annotator

     Annotator analysis engines.

- ae/training/

     Annotators used for training models from human annotated data.

- ae/util/

     Utility analysis engines.

- ae/writer/

     Analysis engines for outputting data to disk.

- cr/

     Collection readers, input sources for documents.

- tools/

     The entire structure above replicated for special analysis engines that do not have typical or regular use cases.

