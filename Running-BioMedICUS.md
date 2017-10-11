See the following if you do not have a GUI: [[Examples without a GUI|Examples-without-a-GUI]]


BioMedICUS Package Contents
------------------------------------------------------------------------------------------------------------------------



After downloading BioMedICUS or installing using the Maven build system, there will be a release folder that contains all the necessary files to run BioMedICUS.

*   config: configuration files such as .properties

*   **desc: UIMA descriptor files**

    -   ae - location for pipelines/aggregates of multiple annotators
    -   ae/annotator - standard location for annotators
    -   ae/writer - location for writers to output analyzed documents in a specific format
    -   ae/util - utility analysis engines
    -   cr - location for Collection Readers, to read in documents
    -   tools - descriptors for analysis engines in the tools module.
    
*   lib: Compiled and packaged modules of biomedicus and third-party libraries necessary to run biomedicus

*   bin: scripts for running biomedicus tools or uima tools with the correct classpath for biomedicus
    
    -   AV.sh run the UIMA Annotation Viewer.
        [UIMA help](https://uima.apache.org/d/uimaj-2.6.0/tools.html#ugr.tools.annotation_viewer)
    -   CPM.sh run the UIMA Collection Processing Engine Configurator.
        [UIMA help](https://uima.apache.org/d/uimaj-2.6.0/tools.html#ugr.tools.cpe)
    -   CVD.sh run the UIMA CAS Visual Debugger.
        [UIMA help](https://uima.apache.org/d/uimaj-2.6.0/tools.html#ugr.tools.cvd)
    -   runClass.sh run any executable java class within the biomedicus classpath
    -   runCPE.sh run a cpe desciptor directly without opening the visual interface

Running Examples
-----------------------------

The simplest format for the input files is plain text; however, our system also currently has collection readers defined for certain XML formats as well as text stored in a database. Here, we will show how to run BioMedICUS on a collection of plain text files.

### Collection Processing Manager

After successful installation is completed, the simplest way to start is to use the default annotation pipeline with a
UIMA provided graphical user interface - Collection Processing Manager (CPM).

To run the Collection Processing Manager, open a terminal, and browse to the root folder of the BioMedICUS installation

 - Downloaded BioMedICUS:
    
     cd {folder biomedicus was extracted to}/biomedicus-distribution-1.6.0-release/
 
 - Built BioMedICUS:
  
     cd {folder biomedicus was checked out to}/biomedicus/biomedicus-distribution/target/biomedicus-distribution-1.6.0-release/   

Next, run the CPM.sh shell script:

    ./bin/CPM.sh

### Selecting example CPE Descriptors

If you have a cpe descriptor file already created, you can load the CPM descriptor by browsing to the "File" menu in the
CPM and selecting "Open CPE Descriptor." From there a file dialog will popup and you can browse to your CPE Descriptor
file. BioMedICUS comes with a pre-built CPE Descriptor file, located at:

     biomedicus-*-release/examples/plaintext/PlainTextCPM_Example.xml

### Viewing results

After the process completes, you can view the results with the Annotation Viewer (AV.sh) like this:

    ./AV.sh 

When AV starts, you can point it to the output directory ../examples/plaintext/output. You will also need to point AV to
the type system that was used by the BioMedICUS pipeline, the type system is outputted to the same directory as the XMI
files.

### Running CPEs without the CPM Wizard

You can also run a CPE directly without launching the UI by using the runCPE.sh script:

    ./runCPE.sh /path/to/CpeDescriptor.xml


## Performance and Memory Considerations

BioMedICUS has a number of large models that can either be stored in memory or read off the disk. How much memory BioMedICUS requires, how fast it starts up, and how fast it processes documents are all dependent on which models it loads into memory and which models it leaves on the disk. For more info on configuring these models see [[Performance and Memory Considerations|Performance-and-memory-considerations]]