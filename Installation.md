Along with the source code, we also release distribution of all the files required to immediately start running. You can
download this file and appropriate model files at [http://athena.ahc.umn.edu/biomedicus-downloads/](http://athena.ahc.umn.edu/biomedicus-downloads/).

Prerequisites
------------------------------------------------------------------------------------------------------------------------

The following 3rd-party tools need to be installed to download, compile and run BioMedICUS:

 1.  Java SE Development Kit 8: [download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
 2. OS X or other *nix operating system, windows not officially supported.
 3. BioMedICUS currently requires around 12 gb of memory to function properly.

### Optional Prerequisites (for working with source code)

 1.  Git: [download](http://git-scm.com)
 2.  Maven: [download](http://maven.apache.org)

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

### Option A: Install prebuilt version of BioMedICUS

Download a "biomedicus-distribution-VERSION-release.zip" file from [https://github.com/nlpie/biomedicus/releases](https://github.com/nlpie/biomedicus/releases) and extract to your system. This folder contains the files necessary for running BioMedICUS.

### Option B: Compile and install from source code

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

The model files are available at [http://athena.ahc.umn.edu/biomedicus-downloads/](http://athena.ahc.umn.edu/biomedicus-downloads/).

Next Steps
----------
After you have a working release of BioMedICUS, either by downloading a release version or by [[building from source|Building-from-source]], see [[running BioMedICUS|Running-BioMedICUS]] for information on how to run the processing pipeline.