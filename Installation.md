Along with the source code, we also release distribution of all the files required to immediately start running. You can
download this file and appropriate model files at [http://athena.ahc.umn.edu/biomedicus-downloads/](http://athena.ahc.umn.edu/biomedicus-downloads/).

Prerequisites
------------------------------------------------------------------------------------------------------------------------

The following 3rd-party tools need to be installed to download, compile and run BioMedICUS:

 1.  Java SE Development Kit 8: [download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

 2.  Git: [download](http://git-scm.com) \(optional, only required for checking out the project source code\)

 3.  Maven: [download](http://maven.apache.org) \(optional, only required for building the project from source\)

Environment Variables
------------------------------------------------------------------------------------------------------------------------

The following environment variables need to be set:

 1. JAVA_HOME: 

    *   On OS X, after installing Java SE Development Kit, you can find the path to the installation by typing this
    command:

        /usr/libexec/java_home

    *   Open the .bash_profile file in your favorite text editor and add the following statement:

        export JAVA_HOME="path-to-java-home-from-previous-step"

    *   Save the .bash_profile, close it and then run the following:

        source .bash_profile

    *   Try 'echo $JAVA_HOME' to make sure the environment is pointing to the right Java version (currently 1.8.0)
 

Getting BioMedICUS
------------------------------------------------------------------------------------------------------------------------

If you wish to compile BioMedICUS from source, instead of using the prepackaged version above, the following 
instructions are provided.

At a command prompt, change directories to where you want to install BioMedICUS, and then enter:

    git clone https://github.com/nlpie/biomedicus.git

Notes: 

*    This clone command will create a subdirectory called 'biomedicus' in the current working directory and create
     a git repository under that subdirectory.


Downloading Large Model Files
------------------------------------------------------------------------------------------------------------------------
BioMedICUS requires a corresponding set of data files. These are labeled as biomedicus-${open/umls}-data-${version}. There are two versions of the data:

- Open: Models built using freely redistributable UMLS data
- Closed: Models built using UMLS data that requires an UMLS license (includes SNOMED-CT). 

Once you have downloaded the data files, either extract to the data folder in the biomedicus home directory or extract somewhere on your system and set the data directory using a method like setting BIOMEDICUS_JAVA_OPTS="-Dbiomedicus.paths.data=" (for more information see [[Configuration-and-runtime-environment]]).

Building BioMedICUS
------------------------------------------------------------------------------------------------------------------------

After cloning completes, run the following to build BioMedICUS

    cd biomedicus
    mvn clean install


Running BioMedICUS
------------------------------------------------------------------------------------------------------------------------

Then maven install phase will create a release product in the distribution module. This directory contains all resources
necessary to run biomedicus.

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

After successful installation is completed, the simplest way to start is to use the default annotation pipeline with a
UIMA provided graphical user interface - Collection Processing Manager (CPM). The simplest format for the input files is
plain text; however, our system also currently has collection readers defined for certain XML formats as well as text
stored in a database. Here, we will show how to run BioMedICUS on a collection of plain text files. To run the pipeline,
first, you will need to create a local directory containing only the files to be processed
(e.g., ./examples/plaintext/input) and move the files to be processed into the newly created directory. We would also
recommend creating an output directory in a nearby location that will contain the output of the pipeline
(e.g., ./examples/plaintext/output).

Next, navigate to the "bin" directory under the BioMedICUS release product:

    cd ./distribution/target/biomedicus-1.6.0-SNAPSHOT/bin

Next, run the CPM.sh shell script:

    ./CPM.sh

If you have a cpe descriptor file already created, you can load the CPM descriptor by browsing to the "File" menu in the
CPM and selecting "Open CPE Descriptor." From there a file dialog will popup and you can browse to your CPE Descriptor
file.

You can also run a CPE directly without launching the UI by using the runCPE.sh script:

    ./runCPE.sh /path/to/CpeDescriptor.xml

To make it easier to start for users new to BioMedICUS and UIMA, we have included an "examples/plaintext" folder with
the BioMedICUS distribution. This folder contains an "input" and "output" subfolders. The ./examples/plaintext/input
folder has a few plain ASCII text files. The ./examples/plaintext/ folder also contains a predefined
PlainTextCPM_Example.launch descriptor file that can be used to start the CPM or be loaded after the CPM has been
started. This launch configuration has relative paths defined - relative to the current working directory from which
CPM.sh is started. So, the best way to use it is to first switch to the "scripts" directory. Try the following:

    cd ./release/scripts
    ./CPM.sh

Follow the instructions for opening a CPE Descriptor and select
${BIOMEDICUS_HOME}/release/examples/plaintext/PlainTextCPM_Example.xml

After the process completes, you can view the results with the Annotation Viewer (AV.sh) like this:

    ./AV.sh 

When AV starts, you can point it to the output directory ../examples/plaintext/output. You will also need to point AV to
the type system that was used by the BioMedICUS pipeline, the type system is outputted to the same directory as the XMI
files.



IntelliJ IDEA Setup (Recommended)
------------------------------------------------------------------------------------------------------------------------

IntelliJ is Java IDE with a Community Edition licensed under the Apache 2.0 license developed by JetBrains S.R.O. You
can find it [here](https://www.jetbrains.com/idea/)

1. Select Import Project
2. Browse to the folder that you cloned the biomedicus code into
3. Select 'Import from external model' and 'Maven'


Eclipse Setup
------------------------------------------------------------------------------------------------------------------------

Prerequisites: Install m2e. [link](http://eclipse.org/m2e/). Recent versions of Eclipse have maven included.

1.  Open eclipse with a workspace folder that is not the BioMedICUS root directory.
2.  Right click in the package explorer and select 'Import'
3.  Expand the 'Maven' folder and select 'Existing Maven Projects'
4.  Select the root directory of the BioMedICUS project using the 'Browse' button
5.  Confirm that 'pom.xml' and a list of modules appear in the 'Projects' pane
6.  Select 'Finish'
7.  Under the 'Biomedicus' project in the 'developer' folder there are .launch files for the Annotation Viewer and the
    Collection Processing Engine Configurator, they should be automatically included in the Run and Debug favorites.
            

Changing settings
------------------------------------------------------------------------------------------------------------------------

The config/biomedicusConfiguration.yml contains most of the configuration parameters for the BioMedICUS system,
including runtime settings for processing and the location of model files.

UIMA defines an annotator's settings in an XML descriptor file. These files are located in the "desc" folder. To change
the behavior of any of the annotators, the available settings can be changed in the files within that folder.